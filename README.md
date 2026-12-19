# Entra ID Identity Lifecycle Lab

A hands-on lab in a personal Microsoft Entra ID tenant that walks through the identity lifecycle: **joiner, mover, leaver, and access review.** I built it to practice the identity and access work I do in my help desk role (access requests, group membership, offboarding, account restoration) in a platform I administer end to end.

> All users, groups and the application are fictional lab data. Screenshots have emails, tenant details and object IDs blacked out.

## Environment

- Microsoft Entra ID **Free** tenant (personal lab, not a production system)
- **Security Defaults** enabled (baseline MFA protection)
- 12 fictional users across three departments (IT, Finance, HR), created from a bulk-create template
- 3 security groups: `SG-IT-Helpdesk`, `SG-Finance-Payroll`, `SG-HR-Records`
- 1 enterprise application: `Initiative Portal (Test)` (linked sign-on, assignment required)
- Plus two admin accounts for lab administration (not shown)

## What I did

| # | Scenario | What it shows |
|---|---|---|
| 1 | **Joiner:** bulk-created 12 users and added them to department security groups | Provisioning and role-based group membership |
| 2 | **Application access:** assigned `SG-Finance-Payroll` to an enterprise app with "Assignment required" | Group-based access; unassigned users never see the app |
| 3 | **Mover:** Noah Kim transferred from Finance to IT | Removed old access, added new access, updated department and title |
| 4 | **Leaver:** Ravi Kumar (contractor) offboarded | Revoked sessions, disabled the account, removed group access, deleted, restored, re-disabled |
| 5 | **Access review:** compared actual group membership to an approved-access roster | Found four problems, removed them, verified the fixed state |

## 1. Joiner and groups

Created 12 users and three security groups, then assigned each user to the group for their department.

![Users](screenshots/01-users-list.png)
![Groups](screenshots/02-groups-list.png)

**Original memberships**

| Group | Members |
|---|---|
| SG-IT-Helpdesk | Evan Brooks, Maya Lopez, Priya Shah, Ravi Kumar |
| SG-Finance-Payroll | Dana Fox, Grace Owens, Luis Ortega, Noah Kim |
| SG-HR-Records | Chris Hale, Jo Bennett, Sam Patel, Tara Nguyen |

## 2. Application access

Added an enterprise app with **Assignment required = Yes** and assigned only `SG-Finance-Payroll`.

![App properties](screenshots/06-enterprise-app-properties.png)
![Users and groups](screenshots/06b-enterprise-app-users-and-groups.png)

**Result:** Noah (Finance) sees the tile in My Apps. Maya (IT) does not.

![Noah sees the tile](screenshots/07-myapps-noah-tile.png)
![Maya has no tile](screenshots/08-myapps-maya-no-tile.png)

### Troubleshooting: redirect loop

First test: launching the app failed with *"App launch failed: not configured for single sign-on,"* and then with **ERR_TOO_MANY_REDIRECTS.**

- **Cause:** the app used *linked sign-on*, and the Sign-on URL was set to the app's own launcher address, so it redirected to itself in a loop.
- **Fix:** pointed the Sign-on URL at a different destination (`https://example.com`) and retested. The loop stopped.
- **Takeaway:** the first error was about SSO mode (linked sign-on doesn't add SSO), and the second was a configuration loop. They looked like one problem but were two.

![Linked sign-on fixed](screenshots/06c-enterprise-app-linked-signon-fixed.png)

## 3. Mover: Finance to IT

Noah Kim transferred from Finance to IT.

1. Removed him from `SG-Finance-Payroll`
2. Added him to `SG-IT-Helpdesk`
3. Updated Department to **IT** and Job title to **Help Desk Analyst**
4. Retested: his Initiative Portal tile disappeared

![Noah's groups after](screenshots/10-noah-groups-after.png)
![Noah's properties](screenshots/11-noah-properties.png)
![Tile gone](screenshots/12-myapps-noah-tile-gone.png)

**Why it matters:** if you only add access on a transfer, the person keeps old access they no longer need (access creep).

## 4. Leaver: contractor offboarding

Ravi Kumar's contract ended.

1. Revoked sessions
2. Disabled the account (**Account enabled = No**)
3. Removed him from `SG-IT-Helpdesk`
4. Deleted the account (recoverable for 30 days)
5. Restored it from **Deleted users**, then disabled it again
6. Confirmed no group memberships came back

![Ravi disabled](screenshots/14-ravi-profile-disabled.png)

The restore exercise mirrors a real restoration request: bring the account back, then confirm it comes back with no active access.

## 5. Access review

I compared each group's actual members to an **approved-access roster** (`roster.csv`).

> **Disclosure:** I planted four problems on purpose to practice the process. The findings were written up *after* remediation in this run. In real work, findings are recorded and approved before changes are made.

**Findings**

| # | User | Group | Issue | Decision | Reason |
|---|---|---|---|---|---|
| 1 | Dana Fox | SG-HR-Records | Finance employee in HR records group | Remove | Department is Finance; approved group is SG-Finance-Payroll; no HR role or need |
| 2 | Jo Bennett | SG-Finance-Payroll | HR employee in payroll group | Remove | Department is HR; approved group is SG-HR-Records; no Finance role or need |
| 3 | Chris Hale | SG-IT-Helpdesk | HR employee in IT help desk group | Remove | Department is HR; approved group is SG-HR-Records; no IT role |
| 4 | Ravi Kumar | SG-IT-Helpdesk | Disabled, terminated contractor still a member | Remove | Contract ended; account disabled; no approved group; orphaned access |

**What I checked for each member**
1. Does the department match the group?
2. Is the person still active?
3. Is there a business reason for this access?
4. Did they move roles and keep old access?

See [`docs/Access_Review_KB_Guide.pdf`](docs/Access_Review_KB_Guide.pdf) for the procedure with annotated screenshots.

**Fixed state**

![Finance fixed](screenshots/finance-fixed.png)
![HR fixed](screenshots/hr-fixed.png)
![IT fixed](screenshots/it-fixed.png)

All removals are recorded in [`change-log.csv`](change-log.csv) with a reference to the finding and an approver field (marked as simulated in this lab).

## Lessons learned

- **Group-based access is cleaner than per-user access.** One group change updates every app that group is assigned to.
- **Movers are the easy ones to miss.** Access is added fast and removed slowly, so reviews matter.
- **Disabling is not offboarding.** Sessions, group membership and the account itself all need handling.
- **A disabled user can still hold access.** A disabled account that is still in a group is orphaned access and shows up in a review.
- **Keep a change log.** Every change needs a date, a reason, a reference and an approver.
- **Two errors that look the same can have different causes.** The SSO error and the redirect loop needed separate fixes.

## Limits of this lab

- Entra ID **Free** tier: no Conditional Access policies and no Identity Governance access reviews yet. Security Defaults provided baseline MFA instead.
- Linked sign-on only. I have **not** configured SAML or OIDC single sign-on in this lab.
- Cloud-only identities. No on-premises Active Directory sync.
- Manual administration through the portal. Scripting (PowerShell, Microsoft Graph) is a planned next step.

## Next steps

- [ ] Conditional Access (require MFA for the Finance group) and a real Entra access review, using a trial license
- [ ] PowerShell / Microsoft Graph scripts to provision and offboard users
- [ ] A short Python script that compares group exports against the roster
- [ ] SC-300 study using this tenant

## Repository contents

```
entra-id-lab/
├── README.md
├── roster.csv              approved access (no passwords, no emails)
├── findings.csv
├── change-log.csv
├── docs/
│   └── Access_Review_KB_Guide.pdf
└── screenshots/
```

## Notes

I used AI assistance (Claude) for guidance and study while working through this lab. I performed every step in my own tenant, and I can walk through each one.
