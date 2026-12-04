# Microsoft Entra ID – Zero Trust & Conditional Access

**IAM Portfolio Project | Microsoft Entra ID | Zero Trust Architecture | Conditional Access**

## Project Overview

A practical Identity and Access Management (IAM) project focused on designing and evaluating Conditional Access policies within Microsoft Entra ID.

The project demonstrates how Zero Trust principles can be applied through identity-based access controls, stronger authentication for privileged accounts, restrictions on legacy authentication, and device compliance requirements.

Four Conditional Access policies were configured in a dedicated test tenant and set to **Report-only** while their configuration and applicability were evaluated using the Conditional Access What If tool.

### Objectives

- Configure a baseline MFA policy for user access.
- Apply phishing-resistant authentication to a dedicated privileged test account.
- Restrict legacy authentication client types.
- Require compliant devices for a limited test group accessing Office 365.
- Evaluate policy applicability using Conditional Access What If.
- Document policy scope, grant controls, testing evidence and implementation limitations.

## Architecture

The diagram illustrates the Conditional Access evaluation workflow, from test identities and sign-in context through policy evaluation and access-control decisions.

```mermaid
flowchart TD
    A[Microsoft Entra ID test users and groups] --> B[Conditional Access policies]
    B --> C[Sign-in context and target resource]
    C --> D[Conditional Access evaluation / What If]
    D --> E[Policies that apply]
    D --> F[Policies that do not apply]
    E --> G[Grant controls and policy result]
    G --> H[Evidence review before enforcement]
```

### Architecture workflow

1. Test identities and security groups are created in Microsoft Entra ID.
2. Conditional Access policies define the users, resources and sign-in conditions in scope.
3. The What If tool simulates sign-in scenarios for selected identities and resources.
4. Microsoft Entra evaluates which policies apply and displays their configured controls.
5. Policy configuration and evaluation evidence are reviewed before any enforcement decision.

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Entra ID | Identity and access management |
| Conditional Access | Identity-based access policies |
| Multi-Factor Authentication (MFA) | Additional authentication requirement |
| Authentication strengths | Phishing-resistant authentication for privileged access |
| Microsoft Entra admin centre | Policy and identity administration |
| Conditional Access What If | Simulated policy applicability evaluation |
| Microsoft 365 / Office 365 | Target cloud resource for testing |
| Microsoft Intune | Device compliance management dependency |
| GitHub | Source control and project documentation |

## Lab Environment

The project was developed in a dedicated Microsoft Entra ID test tenant using fictional identities and security groups.

### Test Users

| Test identity | Example role | Testing purpose |
|---|---|---|
| Alice Morgan | Finance Analyst | Standard user MFA evaluation |
| Bob Williams | IT Support Engineer | Legacy authentication evaluation |
| Carol Bennett | HR Manager | Device compliance policy evaluation |
| David Carter | External Contractor | Contractor identity in the lab |
| Emma Foster | Privileged Administrator | Privileged account authentication evaluation |
| Frank Hughes | Guest User | Guest identity in the lab |

### Security Groups

| Security Group | Purpose |
|---|---|
| SG-Finance-Users | Finance department users |
| SG-IT-Users | IT department users |
| SG-HR-Users | Human Resources users |
| SG-Contractors | External contractor accounts |
| SG-IAM-Administrators | IAM administration |
| SG-Access-Review-Test | Limited scope for access-control testing |

A dedicated emergency-access identity should remain separate from normal test users and be excluded from policies where appropriate. No production identities are used for this lab.

## Conditional Access Policy Implementation

All four policies were configured in **Report-only** mode during testing. The screenshots below show the settings captured in the Entra admin centre; they are configuration evidence, not proof of successful live enforcement.

### 1. CA001 – Require MFA for All Users

**Purpose:** Establish a baseline requirement for multifactor authentication across user access.

| Setting | Configuration |
|---|---|
| Users | All users, with specific exclusions |
| Target resources | All resources |
| Grant control | Require multifactor authentication |
| Policy mode | Report-only |

The policy evaluates standard user sign-ins and identifies where multifactor authentication would be required.

### 2. CA002 – Protect Privileged Accounts

**Purpose:** Apply stronger authentication requirements to privileged identities.

| Setting | Configuration |
|---|---|
| Users | Specific privileged test account |
| Test identity | Emma Foster |
| Target resources | All resources |
| Grant control | Authentication strength – Phishing-resistant MFA |
| Policy mode | Report-only |

This policy demonstrates stronger authentication for administrative access. The configured authentication strength is intended to require phishing-resistant methods rather than relying solely on a basic MFA requirement.

### 3. CA003 – Block Legacy Authentication

**Purpose:** Restrict access attempts using legacy authentication client types that do not support modern authentication controls.

| Setting | Configuration |
|---|---|
| Users | All users, with specific exclusions |
| Target resources | All resources |
| Client app types | Exchange ActiveSync clients and Other clients |
| Grant control | Block access |
| Policy mode | Report-only |

The policy targets both legacy client categories selected in the Conditional Access configuration. In Report-only mode, the policy evaluates the potential impact but does not itself block sign-ins.

### 4. CA004 – Require Compliant Devices

**Purpose:** Add a device-trust requirement for access to a selected cloud resource.

| Setting | Configuration |
|---|---|
| Users and groups | SG-Access-Review-Test |
| Target resource | Office 365 |
| Grant control | Require device to be marked as compliant |
| Policy mode | Report-only |

The policy uses a limited test group and Office 365 as its target resource. Actual device-compliance enforcement depends on suitable Microsoft Intune enrolment, compliance policies and licensing.

**Scope validation:** The supplied policy screenshot shows `SG-Access-Review-Test` selected. The supplied membership screenshot is for `SG-Finance-Users`, so it does not establish that Carol Bennett belongs to the CA004 target group. Confirm the target group's membership before treating the Carol Bennett scenario as validated.

## Conditional Access What If Analysis

The Conditional Access What If tool is used to simulate sign-in scenarios and identify which policies apply to a selected identity, resource and sign-in context.

The planned scenarios use Windows as the device platform and Office 365 SharePoint Online as the target cloud resource. The client application is varied for legacy authentication testing.

### Test scenarios

| Policy | Test identity | Scenario | Expected policy evaluation |
|---|---|---|---|
| CA001 – Require MFA | Alice Morgan | Standard browser sign-in | CA001 should apply with the MFA grant control |
| CA002 – Protect Privileged Accounts | Emma Foster | Privileged browser sign-in | CA002 should apply with phishing-resistant MFA; CA001 may also apply |
| CA003 – Block Legacy Authentication | Bob Williams | Exchange ActiveSync | CA003 should apply with Block access; CA001 may also apply |
| CA003 – Block Legacy Authentication | Bob Williams | Other clients | CA003 should apply with Block access; CA001 may also apply |
| CA004 – Require Compliant Devices | Carol Bennett | Browser sign-in | CA004 should apply only if Carol is in the selected target group and the simulation context matches the policy |

### What If evidence

Add the What If result screenshots after each scenario has been run and checked. Capture the simulated user, target resource, client app/device context and the policies listed as applying or not applying.

**Planned screenshot filenames:**

- `13-CA001-what-if-results.webp`
- `14-CA002-what-if-results.webp`
- `15-CA003-exchange-activesync-results.webp`
- `16-CA003-other-clients-results.webp`
- `17-CA004-what-if-results.webp`

What If results demonstrate policy applicability for the simulated conditions. They do not demonstrate that MFA was completed, that a device passed compliance, or that legacy access was actually blocked.

### Validation points

- Confirm that the CA004 test identity is a member of `SG-Access-Review-Test`.
- Run and capture separate CA003 What If tests for Exchange ActiveSync and Other clients.
- Check the What If output against the intended policy scope and grant controls before recording a test as passed.
- Retain the result showing policies that do not apply as well as policies that do apply, where useful to explain policy scope.

## Screenshots and Implementation Evidence

The following screenshots document the lab environment and the four Conditional Access policy configurations. Store the image files in the repository's `Screenshots/` directory using the exact filenames below.

### Lab setup

#### 1. Conditional Access Overview

Conditional Access management area in the Microsoft Entra admin centre.

![Conditional Access Overview](Screenshots/01-conditional-access-overview.webp)

#### 2. Bulk User Creation

Fictional test users prepared for the lab environment.

![Bulk User Creation](Screenshots/02-bulk-operations-create.webp)

#### 3. Security Groups

Departmental, contractor and IAM security groups configured in the tenant.

![Security Groups](Screenshots/03-security-groups.webp)

#### 4. Dynamic Membership Rules

Example dynamic membership rule using the user department attribute.

![Dynamic Membership Rules](Screenshots/04-dynamic-membership-rules.webp)

#### 5. Group Membership

Example security group and its membership configuration.

![Group Membership](Screenshots/05-group-membership.webp)

### Conditional Access policy configuration

#### 6. CA001 – Require MFA for All Users

Policy overview showing the user scope, target resources and Report-only state.

![CA001 Policy Overview](Screenshots/06-CA001-policy-overview.webp)

#### 7. CA001 – MFA Grant Control

Grant control configured to require multifactor authentication.

![CA001 Grant Controls](Screenshots/07-CA001-grant-controls.webp)

#### 8. CA002 – Privileged Account Authentication

Phishing-resistant MFA authentication strength configured for privileged access.

![CA002 Authentication Controls](Screenshots/08-CA002-authentication-controls.webp)

#### 9. CA003 – Block Legacy Authentication

Policy overview for legacy authentication restrictions.

![CA003 Policy Overview](Screenshots/09-CA003-policy-overview.webp)

#### 10. CA004 – Require Compliant Devices

Policy overview showing the device compliance policy scope.

![CA004 Policy Overview](Screenshots/10-CA004-policy-overview.webp)

#### 11. CA004 – Target Group and Resource

The selected test group and Office 365 resource configuration.

![CA004 Target Configuration](Screenshots/11-CA004-compliance-target.webp)

#### 12. CA004 – Device Compliance Grant Control

Grant control requiring the device to be marked as compliant.

![CA004 Compliance Grant Control](Screenshots/12-CA004-compliance-controls.webp)

### What If evaluation evidence

What If screenshots will be added here after the scenarios have been executed and the results reviewed. See the planned filenames in the What If section above.

## Security Considerations

- All policies remain in Report-only mode during the lab evaluation.
- Do not enable broad blocking policies without validating scope, exclusions and an emergency-access recovery route.
- Use dedicated test identities rather than production accounts.
- Redact tenant identifiers, user principal names, object IDs and other identifying information before publishing screenshots.
- Never commit passwords, access tokens, secrets or authentication material. The bulk user CSV screenshot must not expose actual initial passwords.
- Report-only evaluation does not enforce grant controls or session controls.
- Device compliance enforcement requires appropriate Intune configuration and licensing.

## Licensing and Implementation Limitations

Conditional Access generally requires Microsoft Entra ID P1 or an eligible licensing bundle. Risk-based Conditional Access capabilities require Microsoft Entra ID P2. Device-compliance enforcement depends on suitable Microsoft Intune and Entra licensing.

Licensing and feature availability should be checked in the target tenant. This project documents the configured policy design and simulated evaluation; it does not claim that all controls have been enforced through live sign-ins.

## Limitations and Future Improvements

The current project focuses on four core Conditional Access scenarios and simulated policy applicability.

It does not yet demonstrate:

- Live enforcement of the four policies.
- Completion of MFA challenges during real sign-ins.
- Actual blocking of legacy authentication sign-ins.
- Successful or failed device-compliance enforcement against an enrolled Intune device.
- Extended monitoring of Report-only policy results over time.
- Automated policy deployment or configuration through Microsoft Graph.

### Potential Future Improvements

- Complete and document What If testing for both legacy authentication client categories.
- Confirm CA004 group membership and test with a confirmed member of the selected group.
- Review actual sign-in logs and Report-only evaluation details.
- Monitor policy impact over a representative period before considering enforcement.
- Test with enrolled compliant and non-compliant devices where licensing permits.
- Introduce controlled pilot enforcement with documented rollback procedures.
- Expand the framework to include location-based access, sign-in risk and user risk policies where licensing permits.

## Key Learning Outcomes

This project provided practical experience with:

- Microsoft Entra ID administration.
- Conditional Access policy configuration.
- Zero Trust access principles.
- Multifactor authentication and authentication strengths.
- Privileged identity protection.
- Legacy authentication restrictions.
- Device compliance requirements.
- Conditional Access What If evaluation.
- Policy scope, exclusions and Report-only mode.
- Security testing, evidence capture and IAM documentation.

**Author:** Steven Campbell

**Focus:** Identity and Access Management | Microsoft Entra ID | Zero Trust | Conditional Access | Identity Security