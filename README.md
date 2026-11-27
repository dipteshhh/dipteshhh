<img src="assets/header.svg" alt="Diptesh Shahi Thakuri — Identity and Access Management, Identity Security, Software Engineering" width="1200">

# Diptesh Shahi Thakuri

**Identity & Access Management · Identity Security · Software Engineering**<br>
Computer Science graduate · Greater Cleveland, Ohio

[LinkedIn](https://www.linkedin.com/in/diptesh-shahi-thakuri-5642b624b/) · [Portfolio](https://portfolio-website-rosy-chi-82.vercel.app/) · [GitHub](https://github.com/dipteshhh)

**Email:** [dthakur@rockets.utoledo.edu](mailto:dthakur@rockets.utoledo.edu) · [Compose in Gmail](https://accounts.google.com/AccountChooser/signinchooser?continue=https%3A%2F%2Fmail.google.com%2Fmail%2F%3Fview%3Dcm%26fs%3D1%26to%3Ddthakur%2540rockets.utoledo.edu) · [Compose in Outlook](https://outlook.office.com/mail/deeplink/compose?to=dthakur%40rockets.utoledo.edu)

I build software and hands-on identity governance labs. My work connects SailPoint IdentityIQ workflows, access provisioning, and database verification with a background in software development internship experience and academic research.

Open to entry-level opportunities in IAM, identity security, IT support, application support, and software engineering.

## Featured engineering

### [Enterprise IAM Lifecycle Lab](https://github.com/dipteshhh/enterprise-iam-lifecycle-lab)

**SailPoint IdentityIQ · Java / BeanShell · XML · Oracle · MySQL**

An independently developed enterprise simulation using synthetic HR data and connected database systems. I implemented joiner and primary leaver scenarios, including account provisioning, Oracle account locking, and role-based and direct entitlement removal.

- **Identity foundation:** authoritative HR CSV, account aggregation, Identity Cubes, attribute mapping, identity and manager correlation.
- **Governance and provisioning:** business and IT roles, RBAC, access requests, manager approvals, custom QuickLinks and forms, and Java/BeanShell workflow logic.
- **Troubleshooting:** provisioning plans, connector readback, logging, reconciliation, and independent SQL checks of target accounts and grants.

**Status:** Joiner and primary leaver scenarios implemented and tested in my lab; mover is planned. The [implementation status](https://github.com/dipteshhh/enterprise-iam-lifecycle-lab/blob/main/docs/implementation-status.md) distinguishes captured Oracle evidence from owner-reported lifecycle results, reconstructed source, and remaining test limits. This is educational lab experience.

<details>
<summary>Explore the lifecycle architecture and implementation</summary>

```mermaid
flowchart TD
    HR["Synthetic authoritative HR CSV"] --> IIQ["SailPoint IdentityIQ<br/>Aggregation · correlation · Identity Cubes"]
    IIQ --> GOV["Governance and lifecycle workflows<br/>RBAC · access requests · manager approvals"]
    GOV --> PLAN["Java / BeanShell + XML<br/>ProvisioningPlan · AccountRequest · AttributeRequest"]
    PLAN --> ORACLE["Oracle target<br/>Provision accounts · lock accounts · revoke access"]
    SQL["Independent SQL verification"] --> ORACLE
    ORACLE -. "Aggregation and reconciliation" .-> IIQ
```

Simplified lab design; individual features have different evidence and test coverage. MySQL serves as the IIQ backend and a separate JDBC practice source. The HR CSV simulates an authoritative system.

[Joiner](https://github.com/dipteshhh/enterprise-iam-lifecycle-lab/tree/main/labs/joiner) · [Leaver](https://github.com/dipteshhh/enterprise-iam-lifecycle-lab/tree/main/labs/leaver) · [Captured Oracle tests](https://github.com/dipteshhh/enterprise-iam-lifecycle-lab/blob/main/docs/evidence/oracle-create-modify-2026-11-20.md) · [Architecture](https://github.com/dipteshhh/enterprise-iam-lifecycle-lab/blob/main/docs/architecture/current-lab.md)

</details>

### [LearnEase](https://github.com/dipteshhh/senior-design-LearnEase)

**Next.js · TypeScript · Node.js / Express · SQLite · OpenAI API**

Sole creator of an AI-assisted educational application for my University of Toledo senior design project and academic research co-op. I independently designed and developed the application, including document processing, study-guide generation, authentication, and asynchronous backend workflows, with attention to academic integrity.

[Source code](https://github.com/dipteshhh/senior-design-LearnEase) · [Engineering case study](https://portfolio-website-rosy-chi-82.vercel.app/projects/learn-ease)

### [Personal Portfolio](https://github.com/dipteshhh/portfolio)

**Next.js · React · TypeScript · Tailwind CSS**

A responsive engineering portfolio with project case studies, experience, and contact information.

[Live portfolio](https://portfolio-website-rosy-chi-82.vercel.app/) · [Source code](https://github.com/dipteshhh/portfolio)

## Technical skills

Hands-on work in personal labs, software projects, a software development internship, and research:

| Area | Technologies and practices |
| --- | --- |
| Identity security & governance | SailPoint IdentityIQ, identity lifecycle management, RBAC, identity correlation, entitlements, access requests and approvals, joiner and leaver automation |
| Programming & scripting | Java, BeanShell, SQL, XML, TypeScript, JavaScript |
| Application engineering | Next.js, React, Node.js, Express, REST APIs, asynchronous workflows |
| Databases & infrastructure | Oracle Database, MySQL, SQLite, JDBC, Apache Tomcat, Docker |
| Development & troubleshooting | Git, GitHub, DBeaver, logging, SQL verification, provisioning troubleshooting |

## Credentials & professional development

| Completed credential | Issuer | Earned |
| --- | --- | --- |
| SailPoint Identity Security Leader | SailPoint | November 2026 |

<!-- Add a public verification link to the credential name when available. -->

**Planned learning and credentials**

- [Microsoft Applied Skills: Administer Active Directory Domain Services (APL-1008)](https://learn.microsoft.com/en-us/credentials/applied-skills/resources/study-guides/apl-1008): Windows Server, AD DS, users and groups, Group Policy, DNS, and directory administration. DHCP and help desk scenarios are also planned lab extensions.
- [Microsoft Certified: Identity and Access Administrator Associate (SC-300)](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/).
- SailPoint Identity Security Cloud (ISC) hands-on training and lab work.

## Education & research

**University of Toledo — Bachelor of Science in Computer Science**

Software development internship and undergraduate research experience. LearnEase connects my senior design and research co-op work; I contributed to a research manuscript prepared for ASEE.

---

Interested in my work? [Explore the IAM lab](https://github.com/dipteshhh/enterprise-iam-lifecycle-lab), [read my case studies](https://portfolio-website-rosy-chi-82.vercel.app/), or [connect on LinkedIn](https://www.linkedin.com/in/diptesh-shahi-thakuri-5642b624b/).
