# Six examination questions for cloud workload authentication

The FFIEC has addressed system-to-system authentication since August 2021. What does not exist is a set of questions specific enough that an institution's answer either produces evidence or exposes the gap.

These six are drafted to be answerable. Each names the artifact the institution would have to produce, and each has a failure mode that is visible in the answer rather than in the follow-up.

They are offered as a starting point for discussion, not as a substitute for supervisory judgment.

---

### 1. Credential verification on paths into regulated data

> For each service-to-service call path that reaches a system of record feeding BSA reporting, what credential does the receiving service verify, and what does it verify it against?

**Evidence that satisfies.** A per-path inventory naming, for each receiving service, the credential type, the issuing authority, and the verification step in the receiving service's own request handling.

**Answer that exposes the gap.** Any answer in which the receiving service verifies nothing because the mesh, the load balancer, or the endpoint policy is described as having already done so. That is authorization upstream, not authentication at the resource.

**Boundaries.** TB-1, TB-4.

---

### 2. mTLS termination point

> Where is mTLS terminated relative to the workload process, and what traverses the segment between the termination point and that process?

**Evidence that satisfies.** A termination diagram per ingress path, with the trust state of each segment marked, and the mechanism protecting any segment that is unencrypted.

**Answer that exposes the gap.** "mTLS is enforced at the load balancer" offered as a complete answer. In ALB verify mode the workload receives an assertion it did not perform and cannot confirm.

**Boundary.** TB-1.

---

### 3. Role-assumption graph

> Produce the role-assumption graph, including cross-account edges. Identify every path of length two or greater that terminates at an in-scope data store.

**Evidence that satisfies.** A generated graph with paths enumerated, and a change-management record showing it is regenerated when cross-account integrations change.

**Answer that exposes the gap.** IAM Access Analyzer findings presented as the graph. Access Analyzer evaluates edges inside a declared zone of trust, per Region. It does not compute transitive paths, and a chain in which each hop is internally trusted produces no finding.

**Boundary.** TB-3.

---

### 4. Workload conditions on endpoint policies

> Which VPC endpoint policies constrain access by workload attribute rather than by IAM principal alone, and which condition keys implement that constraint? For services that do not support VPC endpoints, what compensates?

**Evidence that satisfies.** The policies themselves, the condition keys in use, and an explicit list of services excluded from the control with the compensating measure for each.

**Answer that exposes the gap.** A principal-scoped endpoint policy offered as a workload control, or a claim of `aws:EC2InstanceSourceVPC` coverage with no accounting of the services where `aws:SourceVpc` is not populated.

**Boundary.** TB-2.

---

### 5. Ambient credential reachability

> For workloads on EC2 and EKS, is IMDSv2 enforced with a hop limit of 1, and is metadata access additionally blocked at the network layer?

**Evidence that satisfies.** Configuration state across the fleet, not policy intent, with the proportion of instances actually enforcing it and the age distribution of those that do not.

**Answer that exposes the gap.** A policy requiring IMDSv2 with no measurement of enforcement, or IMDSv2 enforcement offered without the network-layer control. Published guidance is explicit that IMDSv2 alone is insufficient.

**Boundary.** TB-5.

---

### 6. Credential lifetime and issuance

> What is the maximum credential lifetime for service-to-service authentication, and what component issues and rotates those credentials?

**Evidence that satisfies.** A named issuing component, a stated maximum lifetime, and the reauthentication interval.

**Answer that exposes the gap.** Long-lived or ambient credentials, or an answer naming AWS STS as the issuer without a workload-scoped identity above it. NIST SP 800-207A requires a short-lived, cryptographically verifiable identity credential authenticated per connection and reauthenticated regularly, with certificate lifetimes as short as fifteen to thirty minutes.

**Boundaries.** TB-2, TB-4, TB-5.

---

## Why these six

Each maps to a boundary in [`trust-boundary-mapping.md`](trust-boundary-mapping.md), and together they cover all five. None requires the examiner to accept a new theory of zero trust. Each asks for an artifact the institution either has or does not.

The distinction they are built to surface is the one in the mapping document: an institution can demonstrate mature IAM, documented segmentation, and a written zero-trust policy, satisfy every question a current framework asks, and still be unable to answer question 1.
