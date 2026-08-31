# aws-trust-boundaries

A reference architecture diagram for a representative AWS financial workload, annotating the points where a request is authorized without the calling workload being authenticated, with each boundary mapped to the NIST SP 800-207A requirement it leaves unmet and to a question a supervisory examiner could ask to detect it.

<picture>
  <img alt="Trust boundaries in a representative AWS financial workload: five numbered boundaries marking points where a request is authorized without the calling workload being authenticated" src="diagram/trust-boundaries.svg">
</picture>

## What this is

An IAM role assumption proves that the AWS control plane accepted a signed request from a principal holding the right permissions. It does not prove that the process making the call is the workload the role was assigned to.

That distinction is not a subtlety. It is the surface lateral movement exploits after an initial credential compromise, and in financial cloud environments, where the same infrastructure that processes payments feeds Bank Secrecy Act reporting and sanctions screening, it reaches the integrity of controls federal supervisors rely on.

NIST closed the specification gap in September 2023. SP 800-207A, ID-SEG-REC-2:

> "Each service should present a short-lived cryptographically verifiable identity credential to other services that is authenticated per connection and reauthenticated regularly."

This repository maps five AWS constructs that satisfy current supervisory expectations on paper and fail that requirement in deployment.

## Contents

| Path | What it is |
|---|---|
| [`diagram/trust-boundaries.svg`](diagram/trust-boundaries.svg) | The annotated architecture. Five numbered boundaries. |
| [`docs/trust-boundary-mapping.md`](docs/trust-boundary-mapping.md) | Per boundary: what the control verifies, what it does not, the standard it fails, the supervisory anchor, and what closing it requires. |
| [`docs/examination-questions.md`](docs/examination-questions.md) | Six questions, each with the evidence that satisfies it and the answer that exposes the gap. |
| [`docs/references.md`](docs/references.md) | Every source, with dates and identifiers. |

## The five boundaries

1. **mTLS terminated at the load balancer** rather than at the workload process. In ALB verify mode the workload receives an assertion it did not perform and cannot confirm.
2. **VPC endpoint policies scoped to a role ARN.** These authorize a class of workloads, not a verified one. The `aws:EC2InstanceSourceVPC` condition keys narrow this and stop at services that do not populate `aws:SourceVpc`.
3. **Cross-account role-assumption chains.** Each edge is auditable. The transitive path appears in no single account's policies, and IAM Access Analyzer evaluates edges, not paths.
4. **VPC Lattice auth policies.** AWS's newest east-west control authenticates an IAM principal via SigV4 and permits anonymous principals by configuration. The pattern is structural, not legacy.
5. **Ambient node credentials.** In a default EKS configuration a pod reaches node IMDS and inherits the node role. The pod authenticated as nothing and was authorized by nothing.

## What this is not

It is not an assessment of any institution. The architecture is assembled from patterns in public AWS reference documentation and published vendor research, and nothing here is drawn from any organization's internal systems, controls, thresholds, or incidents.

It is not a deployable module. An infrastructure-as-code companion demonstrating each boundary and its closed counterpart is a possible follow-up; it does not exist yet and is not promised here.

The examination questions are offered for discussion. They are not supervisory guidance and carry no authority.

## Companion writing

The argument this diagram supports is set out at [zagran.dev](https://zagran.dev).

## Citing

See [`CITATION.cff`](CITATION.cff). If you reuse the diagram in slides or a report, attribution under CC BY 4.0 is all that is required.

## License

[CC BY 4.0](LICENSE). Documentation and diagram.

---

*Written in a personal capacity. All analysis draws on public standards, public vendor documentation, and published research.*
