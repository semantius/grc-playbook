---
name: grc-playbook
description: >-
  Build a free Governance, Risk, and Compliance (GRC) module on Semantius. Use
  for requests to build a GRC, risk register, compliance management, policy
  management or internal audit system, in any wording. Typical entities:
  Control, Framework, Requirement, Requirement Control Mapping, Evidence,
  Policy, Risk, Department, Issue, Vendor, Audit, Policy Acknowledgment,
  Employee, Policy Version, Risk Control Mapping, Vendor Risk Assessment,
  Incident. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
---

# GRC Playbook

Build a Governance, Risk, and Compliance (GRC) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Control library. Entities: Control. Enums: Control Category.
- Compliance frameworks. Entities: Framework, Requirement, Control,
  Requirement Control Mapping. Enums: Framework Type.
- Evidence collection. Entities: Evidence, Control.
- Policy library. Entities: Policy. Enums: Policy Category.
- Risk register. Entities: Risk, Department. Enums: Risk Category.
- Issue tracking. Entities: Issue.

**Common:**

- Vendor register. Entities: Vendor. Enums: Vendor Category.
- Audits. Entities: Audit, Issue. Enums: Audit Type.
- Policy acknowledgments. Entities: Policy Acknowledgment, Employee, Policy.
- Policy versions and approvals. Entities: Policy Version, Policy.
- Risk and control mapping. Entities: Risk Control Mapping, Control, Risk.
- Vendor risk assessments. Entities: Vendor, Vendor Risk Assessment. Enums:
  Vendor Category.
- Incident register. Entities: Incident. Enums: Incident Type.

**Also available:**

- Asset inventory. Entities: Asset. Enums: Asset Type.
- Risk treatment plans. Entities: Risk Treatment, Risk.
- Control testing. Entities: Control Test, Control.
- Audit requests. Entities: Audit Request, Audit, Evidence.
- Compliance gap assessments. Entities: Compliance Assessment, Requirement
  Assessment, Framework, Requirement.
- Compliance training. Entities: Training Assignment, Training Course,
  Employee.
- Compliance calendar. Entities: Compliance Obligation, Regulator,
  Regulatory Filing.
- Customer security questionnaires. Entities: Approved Answer, Customer,
  Customer Question, Customer Questionnaire.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Automated control monitoring. Entities: Monitoring Test, Monitoring Test
  Result, Control.
- Repeated risk assessments. Entities: Risk Assessment, Risk.
- User access reviews. Entities: Access Review, Access Review Item, Asset,
  Employee.
- Vendor questionnaires. Entities: Questionnaire Answer, Questionnaire
  Question, Questionnaire Template, Vendor, Vendor Questionnaire.
- Business continuity plans. Entities: Business Process, Continuity Plan.
- Corrective action plans. Entities: Corrective Action, Issue.
- Risk library. Entities: Risk, Risk Library Item.
- Policy exceptions. Entities: Policy, Policy Exception.
- Trust center. Entities: Trust Center Access Request, Trust Center
  Document.
- AI system inventory. Entities: AI System.
- Annual audit planning. Entities: Audit, Audit Plan, Auditable Area.
- Audit work programs. Entities: Audit, Audit Procedure.
- Business impact analysis. Entities: Business Impact Analysis, Business
  Process.
- Continuity exercises. Entities: Continuity Exercise, Continuity Plan.
- Control self-assessments. Entities: Control, Control Self-Assessment.
- Regulatory change tracking. Entities: Framework, Regulatory Change,
  Requirement.
- Risk appetite. Entities: Risk, Risk Appetite Statement.
- Vendor contacts. Entities: Vendor, Vendor Contact.
- Conflict of interest disclosures. Entities: Conflict of Interest
  Disclosure, Employee.
- Ethics cases. Entities: Ethics Case.
- Regulatory filings. Entities: Regulator, Regulatory Filing.
- Key risk indicators. Entities: Indicator Reading, Key Risk Indicator,
  Risk.
- AI system reviews. Entities: AI System, AI System Review.
- Audit workpapers. Entities: Audit, Audit Workpaper.
- Breach notifications. Entities: Breach Notification, Incident.
- Business objectives. Entities: Business Objective, Risk.
- Committee membership. Entities: Committee, Committee Member, Employee.
- Controls by department or site. Entities: Control, Control
  Implementation, Department, Location.
- Governance committees. Entities: Committee, Committee Decision,
  Committee Meeting.
- Loss events. Entities: Loss Event, Risk.
- Management certifications. Entities: Management Certification.
- Risk quantification in money. Entities: Risk, Risk Quantification.
- Separate compliance scopes. Entities: Compliance Scope, Control,
  Framework.
- Separate risk registers. Entities: Risk, Risk Register.
- Threat library. Entities: Risk, Threat.
- Vendor engagements. Entities: Vendor, Vendor Engagement.
- Vendor subcontractors. Entities: Fourth Party, Vendor.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Security operations (Asset)
- IT service and asset management (Asset, Department, Employee, Location,
  Vendor)
- Procurement and contract management (Department, Vendor, Vendor Contact)
- Human resources (Department, Employee, Location, Training Course)
- Learning management (Employee, Training Course)
- Board management
- Accounting and finance (Asset, Customer, Department, Employee, Vendor)
- Sustainability reporting
- Privacy management
- Customer service
- Financial crime compliance
- Environment, health and safety (Location)

Similar products: Drata, Hyperproof, LogicGate Risk Cloud, Optro, Vanta,
Onspring, Secureframe, TeamMate Risk & Compliance, ZenGRC.

**Notes (modeling facts the build applies):**

- Incident records when affected people and authorities were notified
  (breach notification laws).
- Incident records when it was judged material (SEC disclosure rule).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `grc` ("Governance, Risk, and Compliance") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   User access reviews, Vendor questionnaires, Business continuity plans,
   Corrective action plans, Risk library and 32 more. Just ask if you want
   to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Vendor register, Audits, Policy
   acknowledgments, Policy versions and approvals, Risk and control mapping,
   Vendor risk assessments, Incident register), and apply any feature
   choices already named in the request. Also available features (Asset
   inventory, Risk treatment plans, Control testing, Audit requests,
   Compliance gap assessments, Compliance training, Compliance calendar,
   Customer security questionnaires) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Governance, Risk, and Compliance" with slug `grc`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
