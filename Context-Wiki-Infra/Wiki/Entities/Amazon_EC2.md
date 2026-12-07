---
type: Service
title: "Amazon EC2"
description: "AWS virtual machines - the IaaS baseline, worth it mainly when you are already in AWS."
wikipedia: "https://en.wikipedia.org/wiki/Amazon_Elastic_Compute_Cloud"
tags: [deployments]
timestamp: "2026-07-27T00:00:00Z"
---

# Amazon EC2

Virtual servers in AWS, in every size from burstable
micro instances upward.

## When it is the right call

- You already use [[Amazon_S3]], [[AWS_KMS]] or
  [[Amazon_SES]] and want everything under one IAM model.
- You need a specific region or compliance posture.
- You want instance roles so the app gets credentials
  without a stored secret — a real
  [[Secrets_Management]] advantage.

## When it is not

Purely as a cheap box. A comparable [[Hetzner_Cloud]] or
[[DigitalOcean]] instance costs less and involves far less
surrounding configuration — and the load balancer, NAT
gateway and managed database that usually come with it
cost more than the instance does. The whole comparison is
[[VPS_Instead_of_Hyperscaler]].

## Watch out for

- Egress charges, which do not exist in the same way at
  the VPS providers.
- Attached EBS volumes and Elastic IPs continue to bill
  after the instance is stopped.
- Encrypt the EBS volume at creation — see
  [[Encryption_at_Rest]]; it cannot be done in place
  later.

## Related

[[One-Box_Deployment]] · [[VPC_and_Security_Groups]] ·
[[Cost_Control]] · [[Cloud_Service_Models]] ·
[[VPS_Instead_of_Hyperscaler]]

## Sources

- [[aws-ec2-get-started]] · [[aws-ebs-encryption]] ·
  [[aws-what-is-vpc]]
