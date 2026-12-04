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

The project architecture is documented in the diagram below. The source image is maintained in the repository's `Diagrams/` directory.

![Microsoft Entra ID Zero Trust and Conditional Access Architecture](Diagrams/architecture.png)

[View architecture diagram](Diagrams/architecture.png)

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

**Scope validation:** The supplied policy screenshot shows `SG-Access-Review-Test` selected. The original membership screenshot shows `SG-Finance-Users`, so it does not establish that Carol Bennett belongs to the CA004 target group. A separate illustrative membership mock-up is included for demonstration, but it is not evidence of actual tenant membership. Confirm membership in the tenant before treating the Carol Bennett scenario as validated.

## Conditional Access What If Analysis

The Conditional Access What If tool is used to simulate sign-in scenarios and identify which policies apply to a selected identity, resource and sign-in context.

The planned scenarios use Windows as the device platform and Office 365 SharePoint Online as the target cloud resource. The client application is varied for legacy authentication testing.

### Test scenarios and observed results

| Policy | Test identity | Sign-in context | Policies listed as applying |
|---|---|---|---|
| CA001 – Require MFA | Alice Morgan | Windows; Browser | CA001 – Require MFA for All Users |
| CA002 – Protect Privileged Accounts | Emma Foster | Windows; Browser | CA001 and CA002 |
| CA003 – Block Legacy Authentication | Bob Williams | Windows; Mobile apps and desktop clients – Exchange ActiveSync | CA001 and CA003 |
| CA004 – Require Compliant Devices | Carol Bennett | Windows; Browser | CA001 and CA004 |

All four policies are shown in **Report-only** mode in the evaluation results. The target resource in the captured scenarios is **Office 365 SharePoint Online**.

### What If evidence

Each consolidated screenshot combines the three related captures in order: identity and target resource, sign-in conditions, and evaluation results.

#### CA001 – Require MFA for All Users

![CA001 What If analysis – Alice Morgan](Screenshots/14-CA001-what-if-results.webp)

The result lists CA001 with the grant control **Require multifactor authentication**.

#### CA002 – Protect Privileged Accounts

![CA002 What If analysis – Emma Foster](Screenshots/15-CA002-what-if-results.webp)

The result lists CA001 and CA002. CA002 uses the **Phishing-resistant MFA** authentication strength.

#### CA003 – Block Legacy Authentication (Exchange ActiveSync)

![CA003 What If analysis – Bob Williams – Exchange ActiveSync](Screenshots/16-CA003-exchange-activesync-results.webp)

The selected client app is **Mobile apps and desktop clients – Exchange ActiveSync**. The result lists CA001 and CA003, with CA003 configured to **Block access**.

#### CA003 – Other clients (illustrative mock-up)

![CA003 Other clients illustrative What If mock-up](Screenshots/17-CA003-other-clients-results-ILLUSTRATIVE.webp)

**Illustrative only:** this generated example depicts the intended Other clients scenario and a simulated Report-only evaluation. It is not genuine tenant evidence and must not be interpreted as confirmation that the What If test was run.

A separate illustrative What If scenario for **Other clients** is provided below. This is a generated mock-up for demonstration only; it is not a capture from the Microsoft Entra tenant and does not prove that the policy was evaluated successfully in the tenant. The Exchange ActiveSync result remains the only genuine What If evidence currently supplied.

#### CA004 – Require Compliant Devices

![CA004 What If analysis – Carol Bennett](Screenshots/18-CA004-what-if-results.webp)

The result lists CA001 and CA004. CA004 is configured to **Require device to be marked as compliant**.

### Validation points

- Confirm that Carol Bennett belongs to `SG-Access-Review-Test` in the live tenant before treating the CA004 identity scope as validated. The generated membership mock-up is illustrative only and does not confirm membership.
- Run and capture a genuine CA003 What If test for **Other clients**; the generated mock-up is not a substitute for this test.
- What If results show simulated policy applicability; they do not prove that MFA was completed, a device passed Intune compliance, or legacy authentication was blocked.
- The portal warns that classic policies are not evaluated by this tool.
- Keep policies in Report-only mode while reviewing impact and exclusions.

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

The original screenshot shows an example group membership configuration. It does not show membership of `SG-Access-Review-Test`.

![Group Membership](Screenshots/05-group-membership.webp)

#### Illustrative – SG-Access-Review-Test Membership

The following generated mock-up demonstrates how a membership view could look if Carol Bennett were a member. It is sample data, not a live Entra capture, and does not confirm actual membership.

![Illustrative SG-Access-Review-Test membership mock-up](Screenshots/05-group-membership-ILLUSTRATIVE.webp)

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

The four consolidated What If screenshots are embedded in the **Conditional Access What If Analysis** section above. Each image combines the identity/resource, sign-in conditions and evaluation result captures.

The CA003 **Other clients** illustrative mock-up is included as `Screenshots/17-CA003-other-clients-results-ILLUSTRATIVE.webp`. A genuine What If capture is still outstanding. The illustrative SG-Access-Review-Test membership mock-up is also included, but actual group membership must be verified in the tenant.

## Security Considerations

- All policies remain in Report-only mode during the lab evaluation.
- Do not enable broad blocking policies without validating scope, exclusions and an emergency-access recovery route.
- Use dedicated test identities rather than production accounts.
- Redact tenant identifiers, user principal names, object IDs and other identifying information before publishing genuine screenshots. Clearly label generated mock-ups and never present them as live tenant evidence.
- Never commit passwords, access tokens, secrets or authentication material. The bulk user CSV screenshot must not expose actual initial passwords.
- Report-only evaluation does not enforce grant controls or session controls.
- Device compliance enforcement requires appropriate Intune configuration and licensing.

## Licensing and Implementation Limitations

This lab was carried out while a Microsoft Entra ID P2 licence was available in the test tenant. The tenant is no longer P2-licensed, so the original P2 configuration and test scenarios may not currently be reproducible without restoring the required licence.

Microsoft Entra ID P1 provides the licensing entitlement for core Conditional Access functionality, including the policy scenarios demonstrated in this project. Microsoft Entra ID P2 includes the P1 Conditional Access capabilities and adds access to Microsoft Entra ID Protection features, including risk-based Conditional Access using user risk and sign-in risk signals.

Although the lab used P2, the four policies documented here do not implement risk-based conditions. P2 was the tenant's available licence tier; it should not be interpreted as a requirement for every policy demonstrated in this project.

The compliant-device scenario also depends on appropriate Microsoft Intune licensing, device enrolment and configured compliance policies. Entra ID P2 alone does not establish device compliance.

Licensing requirements can vary by feature and product integration. Confirm current entitlements for the tenant and users before deploying policies in a production environment.

### Microsoft documentation

- [Microsoft Entra licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing) – licensing entitlements for Microsoft Entra ID P1 and P2, Conditional Access and Identity Protection.
- [Microsoft Entra Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview) – Conditional Access concepts, supported controls and licence requirements.
- [Plan a Conditional Access deployment](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access) – deployment planning, licensing prerequisites, policy design and staged rollout.
- [Troubleshoot Conditional Access with the What If tool](https://learn.microsoft.com/en-us/azure/active-directory/conditional-access/what-if-tool) – how simulated evaluations are configured and interpreted.
- [Microsoft Entra ID Protection risk-based policies](https://learn.microsoft.com/en-us/entra/identity-protection/concept-identity-protection-policies) – P2 capabilities for user-risk and sign-in-risk policies.

This project documents the configured policy design and simulated evaluation; it does not claim that all controls have been enforced through live sign-ins.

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