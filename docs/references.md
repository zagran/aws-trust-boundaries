# References

Every claim in this repository is traceable to one of the sources below. Dates and identifiers are given because several of these documents are commonly cited with the wrong year.

## Standards

**NIST SP 800-207, *Zero Trust Architecture***, August 11, 2020.
https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-207.pdf
Seven tenets, including per-session access granting (tenet 3) and dynamic, strictly enforced authentication and authorization before access (tenet 6). Separates the Policy Engine, which makes the decision, and the Policy Administrator, which establishes or shuts down the communication path, from the Policy Enforcement Point, which enables, monitors, and terminates connections. Framed around moving these components closer to the resource. No revision has been issued.

**NIST SP 800-207A, *A Zero Trust Architecture Model for Access Control in Cloud-Native Applications in Multi-Location Environments***, September 13, 2023.
https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207A.pdf
Note the title: the withdrawn initial public draft read "Multi-Cloud Environments," the final reads "Multi-Location Environments." Identity-based segmentation requirements ID-SEG-REC-1 through ID-SEG-REC-5, quoted where used in this repository. Names SPIFFE and SVIDs. Requires enforcement infrastructure that is "always invoked (non-bypassable), verifiable, and independent of the application code."

**CISA Zero Trust Maturity Model v2.0**, April 2023.
https://www.cisa.gov/zero-trust-maturity-model
Five pillars: Identity, Devices, Networks, Applications and Workloads, Data. Four stages: Traditional, Initial, Advanced, Optimal. The Initial stage was added in v2.0. Encryption of all applicable internal and external traffic sits at Optimal under the Networks pillar's Traffic Encryption function.

## Supervisory guidance

**FFIEC, *Authentication and Access to Financial Institution Services and Systems***, August 11, 2021. OCC Bulletin 2021-36; Federal Reserve SR 21-14.
https://www.occ.gov/news-issuances/bulletins/2021/bulletin-2021-36a.pdf
Scope covers "users accessing financial institution information systems, including employees, board members, third parties, service accounts, applications, and devices," and states that "authentication considerations have extended beyond customers and include employees, third parties, and system-to-system communications." Supersedes the 2005 and 2011 FFIEC authentication guidance.

**FFIEC IT Examination Handbook, *Architecture, Infrastructure, and Operations* booklet**, issued June 30, 2021. OCC Bulletin 2021-30; Federal Reserve SR 21-11.
https://www.occ.gov/news-issuances/bulletins/2021/bulletin-2021-30.html
Rescinded and replaced the 2004 Operations booklet. Zero trust appears at section VII.B, under "VII Evolving Technologies," alongside cloud computing, microservices, and machine learning. No 2024 revision exists.

**FFIEC, *Joint Statement: Security in a Cloud Computing Environment***, April 30, 2020.
https://www.ffiec.gov/sites/default/files/media/press-releases/2020/2020-april-30-cloud-computing-statement.pdf

**FFIEC Cybersecurity Assessment Tool sunset**, announced September 2024, effective August 31, 2025. OCC Bulletin 2024-25.
https://www.ffiec.gov/news/press-releases/2024/an-09-29
The FFIEC declined to update the CAT and directed institutions to refer instead to the NIST Cybersecurity Framework 2.0 and CISA's Cybersecurity Performance Goals.

**Federal Reserve SR 20-24, *Interagency Paper on Sound Practices to Strengthen Operational Resilience***, November 2, 2020; revised June 2, 2026.
https://www.federalreserve.gov/supervisionreg/srletters/SR2024.htm
Applies to firms with average total consolidated assets of $250 billion or more, or $100 billion or more with at least $75 billion in specified cross-jurisdictional activity.

**OCC, *Cybersecurity and Financial System Resilience Report***, June 2026. Filed under the Consolidated Appropriations Act, 2021, Division Q, Section 108.
https://www.occ.gov/publications-and-resources/publications/cybersecurity-and-financial-system-resilience/files/pub-2026-cybersecurity-report.pdf

## AWS documentation

**Mutual authentication for Application Load Balancer**, launched November 2023.
https://aws.amazon.com/about-aws/whats-new/2023/11/application-load-balancer-authenticate-x509-certificate-based-identities/
https://docs.aws.amazon.com/elasticloadbalancing/latest/application/mutual-authentication.html
Two modes: passthrough and verify.

**Restricting where EC2 instance credentials can be used from**, AWS Security Blog, March 6, 2023, updated January 13, 2025.
https://aws.amazon.com/blogs/security/how-to-use-policies-to-restrict-where-ec2-instance-credentials-can-be-used-from/
Introduces `aws:EC2InstanceSourceVPC` and `aws:EC2InstanceSourcePrivateIPv4`. Documents that requests must traverse VPC endpoints for the condition to apply, and that actions such as mounting an EFS file system will be denied.

**VPC Lattice auth policies.**
https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html
SigV4 required when auth type is `AWS_IAM`; both the auth policy and the caller's identity-based policy must explicitly allow. Authenticated caller is an IAM principal. Anonymous principals are supported.

**IAM Access Analyzer.**
https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html
External access analysis applies automated reasoning to resource-based policies within a declared zone of trust, per Region.

**Amazon ECS task execution IAM role.**
https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html
The execution role is assumed by the ECS agent. The task role is what the application's own API calls use. The two are distinct.

## Vendor research

**Datadog Security Labs, deep dive into the EKS Pod Identity feature.**
https://securitylabs.datadoghq.com/articles/eks-pod-identity-deep-dive/
Credential retrieval from `169.254.170.23/v1/credentials` with a projected token, exchanged through `eks-auth:AssumeRoleForPodIdentity` against an explicit `PodIdentityAssociation`. No SPIFFE, no SVID.

**Datadog Security Labs, EKS pods can steal worker nodes' AWS credentials.**
https://securitylabs.datadoghq.com/cloud-security-atlas/vulnerabilities/eks-pods-can-steal-host-credentials/
Default EKS configuration permits pod access to node IMDS. Recommended controls: IMDSv2 required with `http_put_response_hop_limit` of 1, plus a NetworkPolicy blocking the metadata endpoint. States that enforcing IMDSv2 alone is not enough.

**Datadog, State of Cloud Security, 2025.**
https://www.datadoghq.com/state-of-cloud-security/
Statistics cited in this repository: data perimeter adoption at 40 percent of organizations, of which 32 percent use S3 bucket policies and 13 percent use VPC endpoint policies, with fewer than 1 percent applying organization-level SCPs or RCPs; IMDSv2 enforced on 49 percent of EC2 instances, up from 32 percent, and on 14 percent of instances two or more years old.

## Tooling

**PMapper**, NCC Group. Graph-based evaluation of IAM permissions, including privilege-escalation and role-assumption paths.
https://github.com/nccgroup/PMapper

**SPIFFE and SPIRE**, CNCF graduated projects. Workload identity and SVID issuance.
https://spiffe.io

---

## Sources deliberately not used

The canonical public incident matching this attack chain, initial compromise into instance metadata into an IAM role into a cloud data store, is excluded. The mechanism is fully documented in the vendor research above without reference to any named institution, and this repository takes no position on any specific organization's security posture.
