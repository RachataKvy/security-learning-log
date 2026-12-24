# Day 23: AWS enumeration and privilege escalation

| Date | Skill area | Tools |
|---|---|---|
| 2026-12-24 | Cloud security | AWS and its IAM service |

## What it covered

Basic AWS enumeration and privilege escalation, used to regain access to a cloud environment. Enumeration means finding out which identity you hold and what it may do. Privilege escalation means using one of those permissions to get more access than was intended.

The explanations below are standard AWS background in my own words. They don't describe how the room is solved.

## From limited credentials to more access

```mermaid
flowchart TD
    A[AWS credentials<br/>access key or role session] --> B[Identify<br/>which account, which user or role]
    B --> C[Enumerate permissions<br/>inline, managed and group policies]
    C --> D{Can this identity change IAM<br/>or use a stronger role?}
    D -- no --> E[Enumerate what it can read<br/>storage, compute, secrets]
    E --> F{New credentials found?}
    F -- yes --> B
    F -- no --> G[Stop and report]
    D -- yes --> H[Privilege escalation<br/>more permissions than intended]
    H --> I[Reach the resources<br/>that were out of reach]
```

## What I learned

| Idea | Short version |
|---|---|
| IAM decides everything | Identity and Access Management holds the users, groups, roles and policies. Escalation usually abuses a permission that was granted too widely, so there may be no software bug to patch |
| Who am I? | AWS will tell any valid credential which account and identity it belongs to. That call needs no permissions |
| What may I do? | Permissions can come from inline policies, managed policies and group membership. Checking only one of them gives a wrong picture |
| Users and roles | A user can have long-term keys. A role is assumed and gives temporary credentials |
| Two policies on a role | The trust policy says who may assume the role. The permissions policy says what the role may do |
| Deny by default | A request is refused unless a policy allows it, and an explicit deny beats any allow |
| Enumeration loops | Each new identity has different permissions, so the same questions start again |

## Background: permissions that can lead to escalation

This section and the next are background I added after the room. They aren't from the room. Rhino Security Labs published a [list of 21 AWS escalation methods](https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/). A defender can use it as a review list, and most entries fall into a few families:

| Family | Permission to review | What goes wrong |
|---|---|---|
| Rewriting a policy | `iam:CreatePolicyVersion` | A new default version of a policy grants more |
| Attaching or writing a policy | `iam:AttachUserPolicy`, `iam:PutUserPolicy` | An identity gives itself admin rights |
| Becoming another user | `iam:CreateAccessKey` | New keys are made for a stronger user |
| Changing who is trusted | `iam:UpdateAssumeRolePolicy` with `sts:AssumeRole` | A strong role starts trusting the wrong identity |
| Handing a role to a service | `iam:PassRole` with Lambda or EC2 rights | The service runs with the strong role on the attacker's behalf |

## Background: defences

| Defence | Effect |
|---|---|
| Least privilege | Fewer permissions to abuse. Wildcards and `iam:` actions deserve a second look |
| Temporary credentials | A stolen role session expires (1 hour by default, 12 hours at most). A long-term key works until someone disables it |
| MFA, and a protected root user | A stolen password alone is not enough |
| Permissions boundaries | Cap what a policy can grant to an identity |
| Regular clean-up | Unused users, roles and keys are removed before someone finds them |
| CloudTrail monitoring | Shows denied calls in bursts, new access keys, new policy versions and unusual role use |

References: AWS documentation on [policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html), [assuming roles](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) and [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html). MITRE ATT&CK T1078.004 (Cloud Accounts), T1087.004 (Cloud Account discovery), T1580 (Cloud Infrastructure Discovery) and T1548.005 (Temporary Elevated Cloud Access).

## Where it fits

| Track | Link |
|---|---|
| AoC 2026 | [Day 21](day-21.md) was privilege escalation on Linux, through bugs in privileged programs. Here the way up is a permission. [Day 9](day-09.md) (IDOR) is an access control failure inside a web app. [Day 16](day-16.md) traced an attacker in logs, which is CloudTrail's job in AWS |
| ISC2 CC | Domain 3 (access control: least privilege, role-based access) and Domain 4 (cloud) |
| Automotive and OT | Connected cars depend on a cloud backend for telematics and over-the-air updates. UN R155 lists back-end servers among the threats a manufacturer has to consider |

[Back to the day list](README.md)
