# RBAC Design & Implementation — Meridian General Hospital

This is a role-based access control model I designed for a fictional hospital, then actually built out in Microsoft Entra ID — security groups, app roles, the whole thing, not just a diagram on paper.

I wanted to go past "I can explain what RBAC is" and get to "I've sat down, made the hard calls about who should access what, and then implemented those calls in a real identity platform." That gap is where most junior IAM candidates get stuck, so it's the gap I tried to close here.

## The setup

Meridian General Hospital — made up, roughly 500 beds, about 2,000 staff. Five systems matter for this project:

- **EHR** — patient charts, clinical notes, orders
- **Pharmacy** — dispensing, controlled substance tracking
- **Billing/Finance** — claims, invoicing
- **HR** — employee records, payroll
- **General IT** — email, Teams, shared drives

I didn't build a custom app role for general IT — that's just standard M365 access, not something that needs its own bespoke permission model.

## Figuring out the roles

I landed on ten roles that, between them, cover the hospital:

| Role | Department |
|---|---|
| Physician | Clinical |
| Registered Nurse | Clinical |
| Lab Technician | Clinical Support |
| Pharmacist | Pharmacy |
| Billing Clerk | Finance |
| Front Desk / Registration | Admin |
| HR Staff | Human Resources |
| Department Manager | Clinical Management |
| IT Administrator | Information Technology |
| Compliance Officer | Compliance / Legal |

The full matrix, with my reasoning for every single access decision, is here: [`Meridian_RBAC_Role_Matrix.xlsx`](./docs/Meridian_RBAC_Role_Matrix.xlsx)

The one-page policy doc that explains the thinking at a higher level is here: [`Meridian_RBAC_Policy.docx`](./docs/Meridian_RBAC_Policy.docx)

### The principles I kept coming back to

- **Least privilege** — give each role what it actually needs and stop there
- **Separation of duties** — IT Admins run the systems but don't get to read what's stored on them
- **Scope access narrowly where it matters** — clinical write access is limited to a clinician's own patients or own unit, not the whole hospital
- **Keep the audit function independent** — the Compliance Officer can read everything but can't change anything, anywhere
- **Minimum necessary, per HIPAA** — Billing, Front Desk, and HR don't get to see clinical notes they have no reason to see

## Building it in Entra ID

### How it fits together

![RBAC architecture diagram](./docs/rbac-architecture-diagram.png)

Each role became a security group. Those groups get assigned to app roles on a single app registration I called "Meridian Hospital Systems," which represents all five backend systems. I made the app roles granular and scoped on purpose — not just generic Read/Write — so the permissions actually match the access matrix instead of approximating it.

### What's actually built

- **10 security groups** in Entra ID, one per role (`SG-Clinical-Physicians`, `SG-IT-Administrators`, and so on), Assigned membership
- **1 app registration** ("Meridian Hospital Systems") standing in for the five backend systems
- **19 custom app roles**, each one scoped to match a specific line in the access matrix — things like `EHR.Write.OwnPatients`, `Pharmacy.Write.DispenseAndControlledLog`, `IT.Read.All`
- **10 test users**, one representing each role
- **19 role assignments**, mapping every test user to the role(s) they're supposed to have, traceable straight back to the original matrix

### Why test users instead of groups

Entra ID's free tier won't let you assign a security group directly to an app role — that's a P1 feature. I didn't want to spin up a trial license just to make a demo look slightly more "real," so instead I assigned individual test users directly to the app roles. It demonstrates exactly the same access model. In an actual production environment with P1 licensing, this would move to group-based assignment so access is easier to manage as people join, move, and leave.

### Why there's no Conditional Access policy

I wanted to add role-targeted Conditional Access — requiring MFA specifically for IT Admins, Physicians, Pharmacists, and the Compliance Officer — but that's also gated behind P1, and on the free tier the policy builder itself is locked, not just the enforcement. So instead, I confirmed **Security Defaults** is on for the tenant, which gives a baseline: MFA registration required for everyone, legacy authentication blocked. It's not role-aware the way Conditional Access would be, but it's a real control, and I'd rather show that limitation honestly than fake my way around it.

## What's in this repo

```
.
├── README.md
├── docs/
│   ├── Meridian_RBAC_Role_Matrix.xlsx
│   ├── Meridian_RBAC_Policy.docx
│   └── rbac-architecture-diagram.png
└── screenshots/
    └── (Entra ID screenshots from the actual build)
```

## What this project shows

- Designing RBAC from scratch — least privilege, separation of duties, scoped access — not just defining the terms
- Thinking through access decisions the way HIPAA's minimum-necessary standard expects
- Hands-on Entra ID: security groups, app registrations, custom app roles, role assignments
- Knowing where Entra ID's licensing tiers draw the line, and being upfront about it instead of hiding it
- Writing documentation that works for both a technical reviewer and someone checking governance reasoning

---

*Meridian General Hospital is fictional. Built as part of my IAM portfolio. Also see my [JML Automation project](https://github.com/Grammuke/jml-automation), where I built out the Joiner-Mover-Leaver lifecycle in Python against the Microsoft Graph API.*
