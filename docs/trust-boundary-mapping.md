# Trust boundary mapping

Each boundary in [`diagram/trust-boundaries.svg`](../diagram/trust-boundaries.svg) is assessed the same way: what the control actually verifies, what it leaves unverified, which NIST SP 800-207A requirement that failure touches, where the supervisory expectation already sits, and what an examiner would have to ask to detect it.

The architecture is representative rather than observed. It is assembled from patterns in public AWS reference documentation and published vendor research, and every claim below is traceable to a source in [`references.md`](references.md).

## The distinction this document rests on

An IAM role assumption proves that the AWS control plane accepted a signed request from a principal holding the right permissions. It does not prove that the process making the call is the workload the role was assigned to, that the workload has not been compromised since the role was last assumed, or that the data-plane path carrying subsequent traffic is the path evaluated when the decision was made.

NIST SP 800-207A states the requirement that closes this gap directly. ID-SEG-REC-2:

> "Each service should present a short-lived cryptographically verifiable identity credential to other services that is authenticated per connection and reauthenticated regularly."

Four of the five boundaries below fail that requirement. The fifth fails ID-SEG-REC-1.

## Summary

| # | Boundary | Verifies | Does not verify | SP 800-207A |
|---|---|---|---|---|
| 1 | mTLS terminated at the ALB | Client certificate, at the load balancer | Anything on the segment from the load balancer to the workload process | ID-SEG-REC-1, ID-SEG-REC-2 |
| 2 | VPC endpoint policy scoped to a role ARN | That the caller holds credentials for a named IAM role | Which workload holds them, or whether it is the intended one | ID-SEG-REC-2 |
| 3 | Cross-account role assumption chain | Each individual trust relationship | The transitive path formed by the edges together | ID-SEG-REC-3 |
| 4 | VPC Lattice auth policy, `AWS_IAM` | A SigV4 signature from an IAM principal | Workload identity, and nothing at all where anonymous principals are allowed | ID-SEG-REC-2 |
| 5 | Ambient node credential reachable from a pod | Nothing | Nothing. The credential is inherited from placement | ID-SEG-REC-2 |

---

## TB-1. mTLS terminated at the load balancer rather than at the workload

**What is deployed.** AWS added mutual TLS to the Application Load Balancer in November 2023, in two modes. Passthrough forwards the client certificate chain to the target in an HTTP header. Verify validates the certificate against a trust store and terminates the connection at the load balancer.

**What it verifies.** In verify mode, that the client presented a certificate chaining to a trusted CA. That check is real and it happens once, at the edge.

**What it does not verify.** Everything after the termination point. The workload process receives an assertion it did not perform and cannot independently confirm. Traffic between the termination point and the process is unencrypted and unauthenticated inside the pod network or the instance. A process that reaches that internal path, through a compromised sidecar, a network policy gap, or a container escape, sits on the trusted side of the mTLS boundary without ever having authenticated.

**Standard.** ID-SEG-REC-1 requires that communication between any two service endpoints be encrypted "to ensure eavesdropping protection and message authenticity," wherever the endpoints are located. ID-SEG-REC-2 requires per-connection service authentication. SP 800-207A additionally requires that the enforcement infrastructure be "always invoked (non-bypassable), verifiable, and independent of the application code," which a termination point one network hop away from the resource is not.

**Maturity framing.** CISA Zero Trust Maturity Model v2.0 places encryption of all applicable internal and external traffic at the **Optimal** stage of the Networks pillar's Traffic Encryption function. Edge-only mTLS is not an Advanced-stage version of this. It is a different control.

**Supervisory anchor.** FFIEC, *Authentication and Access to Financial Institution Services and Systems* (August 11, 2021), whose stated scope includes "system-to-system communications." The guidance does not say where in the path that authentication must occur, which is the whole question here.

**Examination question.** Question 2 in [`examination-questions.md`](examination-questions.md).

**What closing it requires.** mTLS enforced at the workload process boundary, which means the application or a sidecar bound to it participates in certificate management. Operationally harder, and the only configuration consistent with the non-bypassability requirement.

---

## TB-2. VPC endpoint policies that authorize by principal, not by workload

**What is deployed.** An endpoint policy restricting access to a named role.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::123456789012:role/PaymentProcessorRole"},
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::transaction-records/*"
  }]
}
```

**What it verifies.** That the caller presented valid credentials for `PaymentProcessorRole`.

**What it does not verify.** Which process presented them. In an ECS cluster where several services share a task role, or in a Kubernetes cluster where IRSA binds a role to a service account multiple pods can request, this grants access to a class of workloads. CloudTrail will not separate the callers beyond a session name.

A note on ECS specifically, because the two roles are often conflated: the **task execution role** is assumed by the ECS agent to pull images and write logs. The **task role** is what the application's own API calls use. A task reading from `s3://transaction-records/` is using the task role, and it is task roles that get shared across task definitions in practice.

**The partial mitigation, and where it stops.** In March 2023 AWS introduced the global condition keys `aws:EC2InstanceSourceVPC` and `aws:EC2InstanceSourcePrivateIPv4`, which constrain EC2 instance role credentials to the VPC and private address they were issued to.

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "aws:ec2InstanceSourceVPC": "${aws:SourceVpc}"
    }
  }
}
```

`aws:SourceVpc` is populated only when a request traverses a VPC endpoint, so services without VPC endpoint support fall outside the control, and AWS documents that actions such as mounting an EFS file system will be denied outright. The keys bind a credential to a network location, which is a real improvement over binding it to nothing. They do not bind it to a workload, and they say nothing about which process on the instance is calling.

**Standard.** ID-SEG-REC-2. A role ARN is not a short-lived, cryptographically verifiable, workload-scoped identity credential.

**Deployment reality.** Datadog's 2025 State of Cloud Security study found that two in five organizations use data perimeters in AWS at all. Of those, 32 percent implement them through S3 bucket policies and 13 percent through VPC endpoint policies, while fewer than 1 percent apply them at the organization level through service control policies or resource control policies. The control most often produced as evidence of cloud zero trust is both coarse and rarely placed at the boundary where it would matter.

**Supervisory anchor.** FFIEC AIO booklet (June 30, 2021), section VII.B, which places zero trust under "Evolving Technologies" without attaching examination procedures to it.

**Examination question.** Question 4.

**What closing it requires.** Distinct roles per workload as a floor. Above that, a receiving service that verifies a workload-scoped credential rather than relying on the endpoint policy to have identified the caller.

---

## TB-3. Role-assumption chains that extend trust across account boundaries

**What is deployed.** A role in account A trusts a role in account B, which trusts a role in account C. Standard practice in multi-account architectures, and each link is individually defensible on review.

**What it verifies.** Each edge. Every assumption is authenticated and every one appears in CloudTrail.

**What it does not verify.** The path. The two-hop route from A to C appears in no single account's IAM policies. If account B is compromised, the chain is traversable, and no participant's local policy view shows that.

**Why the obvious tool does not close it.** AWS IAM Access Analyzer's external access analyzer applies automated reasoning to resource-based policies to identify resources reachable from outside a declared zone of trust. It is per-Region and must be enabled in every Region in use. It evaluates edges, not transitive paths. A chain in which each hop sits inside somebody's zone of trust produces no finding at all, which is precisely the shape of the problem.

**Standard.** ID-SEG-REC-3, which requires that services leverage runtime service identity to enforce granular policies. A chain evaluated one edge at a time is not a granular policy over the path.

**Supervisory anchor.** The FFIEC AIO booklet's treatment of interconnectivity and third-party systems, which asks institutions to represent interconnectivity and process flows between the entity and external parties. The institution is responsible for the trust graph, not only the local node.

**Examination question.** Question 3.

**What closing it requires.** Graph-based analysis with tooling built for it, such as PMapper, and an institutional decision that the role-assumption graph is a maintained artifact reviewed in change management for every new cross-account integration.

---

## TB-4. VPC Lattice auth policies, the same pattern in the newest control

**Why this one matters more than the others.** TB-1 through TB-3 all predate 2023, and it would be reasonable to read them as legacy debt that newer services resolve. This boundary shows the pattern is structural.

**What is deployed.** VPC Lattice auth policies are IAM resource-based policies attached to a service or a service network. When the auth type is `AWS_IAM`, requests must carry a valid SigV4 signature, and both the auth policy and the caller's identity-based policy must contain explicit allow statements.

**What it verifies.** A SigV4 signature from an IAM principal: a user, a role, a federated user, a service, or an account.

**What it does not verify.** The workload. And Lattice supports anonymous principals, so a caller inside a VPC attached to the service network that does not sign with SigV4 can still be permitted where the policy allows it. A Layer 7 service-to-service authorization control positioned for zero-trust architectures authenticates a principal rather than a workload, and permits an unauthenticated path by configuration.

**Standard.** ID-SEG-REC-2.

**Examination question.** Questions 1 and 6.

**What closing it requires.** Lattice auth policies used as an authorization layer over a workload-identity layer, not as a substitute for one, with anonymous principals treated as an exception requiring justification rather than a default.

---

## TB-5. Ambient node credentials reachable from a workload

**Why this one is here.** The other four are architectural. This one is a mechanism, fully documented in public vendor research, and it is the shortest path from the abstraction to something an engineer can reproduce in a lab account.

**What happens.** In a default Amazon EKS configuration, a pod can reach the worker node's Instance Metadata Service at `169.254.169.254` and retrieve the node role's credentials with a single HTTP request. No exploit is required beyond whatever gave the attacker execution inside the pod.

**What it verifies.** Nothing. The pod authenticated as nothing and was authorized by nothing. It inherited a role because of where it was running, which is the definition of network-position trust that zero trust exists to eliminate.

**Mitigations, and what they are.** Datadog's published guidance is that enforcing IMDSv2 alone is not sufficient. The recommended configuration is IMDSv2 required with `http_put_response_hop_limit` set to 1, plus a Kubernetes NetworkPolicy blocking pod access to the metadata endpoint. Both are network controls. Neither authenticates a workload; they restrict where an ambient credential can be picked up.

**Deployment reality.** The same study found 49 percent of EC2 instances enforce IMDSv2, up from 32 percent the year before, and that only 14 percent of instances two or more years old do.

**A note on EKS Pod Identity.** EKS Pod Identity is often described as workload identity, and it is not SPIFFE-compatible. It replaces IRSA's implicit OIDC trust-policy condition with an explicit, enumerable association between a service account and a role, retrievable through `ListPodIdentityAssociations`. That is a genuine auditability improvement. The credential it delivers is a standard AWS session token retrieved from a link-local endpoint by way of the `eks-auth:AssumeRoleForPodIdentity` action, not a verifiable identity document bound to the workload. A receiving service still cannot verify who called it. It knows only that AWS accepted a signature.

**Standard.** ID-SEG-REC-2.

**Examination question.** Question 5.

**What closing it requires.** The network mitigations above as a floor, and above them a workload identity substrate. SPIFFE and SPIRE, which NIST names in SP 800-207A, issue SVIDs bound to a specific workload rather than to a role that many workloads share.

---

## What the whole mapping shows

The five boundaries are not five bugs. They are one design assumption applied consistently: that a request carrying credentials the control plane accepts is a request from the workload those credentials were issued to.

That assumption is what an institution's zero-trust documentation encodes when it presents IAM maturity as evidence of zero-trust posture. It is defensible against every question a current examination framework asks, and it is false in every one of the five cases above.
