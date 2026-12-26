---
name: grc-playbook
description: >-
  Build a free Governance, Risk, and Compliance (GRC) module on Semantius. Use
  for requests to build a GRC, risk register, compliance management, policy
  management or internal audit system, in any wording. Typical entities:
  Framework, Framework Requirement, Control, Control Requirement Mapping,
  Department, Risk, Risk Control Mapping, Policy, Compliance Issue, Evidence,
  Control Evidence Mapping, Vendor Risk Assessment, Vendor, Audit, Policy
  Acknowledgment, Employee, Control Test, Risk Treatment, Risk Assessment,
  Compliance Incident, IT Asset, Asset Risk Mapping. Agent-first system of
  record: entities, relationships, roles, permissions, rules and business
  logic, from a data model driven by metadata.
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

- Compliance frameworks. Entities: Framework, Framework Requirement,
  Control, Control Requirement Mapping.
- Control library. Entities: Control, Department, Risk, Risk Control
  Mapping. Enums: Control Category.
- Risk register. Entities: Risk, Department. Enums: Risk Category.
- Policy library. Entities: Policy. Enums: Policy Category.
- Compliance issue tracking. Entities: Compliance Issue.
- Evidence collection. Entities: Evidence, Control, Control Evidence
  Mapping.

**Common:**

- Vendor risk reviews. Entities: Vendor Risk Assessment, Vendor. Enums:
  Vendor Category.
- Audits. Entities: Audit, Compliance Issue.
- Policy acknowledgments. Entities: Policy Acknowledgment, Employee, Policy.
- Control testing. Entities: Control Test, Control.
- Risk treatment plans. Entities: Risk Treatment, Risk.
- Periodic risk assessments. Entities: Risk Assessment, Risk.
- Compliance incident log. Entities: Compliance Incident. Enums: Compliance
  Incident Category.
- IT asset inventory. Entities: IT Asset, Asset Risk Mapping, Risk. Enums:
  Asset Type.

**Also available:**

- Policy versions and approvals. Entities: Policy Version, Policy.
- Policy exceptions. Entities: Policy Exception, Policy.
- Compliance gap assessments. Entities: Compliance Assessment, Requirement
  Assessment, Framework, Framework Requirement.
- Vendor questionnaires. Entities: Questionnaire Template, Vendor
  Questionnaire, Questionnaire Question, Vendor, Vendor Questionnaire Answer.
- Corrective action plans. Entities: Corrective Action, Compliance Issue.
- Evidence requests. Entities: Evidence Request, Evidence.
- User access reviews. Entities: Access Review, Access Review Item,
  Employee, IT Asset.
- Business continuity plans. Entities: Business Continuity Plan, Business
  Process.

**Automations and requirements (not part of the build):**

What has to happen besides people entering records. An integration brings
data from another system or sends it there. An automation repeats, or
follows from a change in another record. A feature with either works without
it, with records entered by hand. A requirement is a tool that Semantius
does not have, and without it the feature does nothing. Set none of them up
during the build. Step 5 writes them down for the user.

- Compliance frameworks: integration, load the requirement texts of each
  framework from its publisher.
- Evidence collection: integration, bring evidence in from the cloud, HR
  and identity systems where it is created.
- Vendor risk reviews: integration, keep the vendor list in sync with the
  purchasing or accounting system.
- Policy acknowledgments: automation, when a policy version is published
  or an employee joins, create the acknowledgments that are due.
- Control testing: automation, create the next test of a control according
  to its test frequency.
- Periodic risk assessments: automation, when an assessment is completed,
  update the current rating of the risk.
- Compliance incident log: integration, bring in incidents from the
  security or IT ticketing tool.
- IT asset inventory: integration, keep in sync with the cloud, device
  management or asset management tool.
- Vendor questionnaires: integration, give vendors a form they can fill in
  without an account and bring the answers back.
- User access reviews: integration, bring in the accounts and their access
  from each system under review.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Automated control monitoring. Entities: Control, Monitoring Check,
  Monitoring Check Result.
- Auditor request lists. Entities: Audit, Audit Request, Evidence.
- Vendor compliance documents. Entities: Vendor, Vendor Document.
- Customer security questionnaires. Entities: Approved Answer, Customer,
  Customer Security Questionnaire, Customer Security Questionnaire Answer.
- Compliance training records. Entities: Employee, Training Completion,
  Training Course.
- AI system inventory. Entities: AI System, AI System Assessment.
- Compliance calendar. Entities: Compliance Duty, Compliance Task.
- Policies linked to controls. Entities: Control, Policy, Policy Control
  Mapping.
- Compliance certifications. Entities: Compliance Certification,
  Framework.
- Business impact analysis. Entities: Business Impact Analysis, Business
  Process, Department.
- Regulatory change tracking. Entities: Framework Requirement, Regulatory
  Change.
- Continuity exercises. Entities: Business Continuity Plan, Continuity
  Exercise.
- Regulatory filings. Entities: Regulator, Regulatory Filing.
- Regulatory obligations register. Entities: Regulator, Regulatory
  Obligation.
- Audit procedures and workpapers. Entities: Audit, Audit Procedure.
- Conflict of interest disclosures. Entities: Conflict of Interest
  Disclosure, Employee.
- Risk acceptance approvals. Entities: Risk, Risk Acceptance.
- Trust center. Entities: Document Access Request, Trust Center Document.
- Control self-assessments. Entities: Control, Control Self-Assessment.
- Annual audit planning. Entities: Audit, Audit Plan, Auditable Entity,
  Department.
- Breach notifications. Entities: Breach Notification, Compliance
  Incident.
- Key risk indicators. Entities: Key Risk Indicator, Key Risk Indicator
  Reading, Risk.
- Separate compliance scopes. Entities: Compliance Scope, Compliance Scope
  Control, Control.
- Separate risk registers. Entities: Risk Register.
- Ethics and compliance cases. Entities: Compliance Case.
- Governance committees. Entities: Committee, Committee Decision,
  Committee Meeting, Committee Member.
- Risk appetite statements. Entities: Risk Appetite Statement.
- Risk library. Entities: Risk Template.
- Governance roles and responsibilities. Entities: Employee, Governance
  Role, Governance Role Assignment.
- Policy approvals by several people. Entities: Policy, Policy Approval,
  Policy Version.
- Reusable control test plans. Entities: Control, Control Test, Control
  Test Plan.
- Business objectives linked to risks. Entities: Business Objective,
  Objective Risk Mapping, Risk.
- Customer security commitments. Entities: Customer, Customer Contract,
  Customer Security Commitment.
- Audit program templates. Entities: Audit, Audit Procedure, Audit Program
  Template, Audit Template Step.
- Regulatory exams and inquiries. Entities: Regulator, Regulatory Inquiry.
- Loss event tracking. Entities: Loss Event, Risk.
- Fourth-party tracking. Entities: Fourth Party, Vendor.
- Loss scenario analysis. Entities: Loss Scenario.
- Vendor engagements. Entities: Vendor, Vendor Engagement.
- Compliance investigations. Entities: Compliance Case, Compliance
  Investigation.
- Vendor contacts. Entities: Vendor, Vendor Contact.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- IT Service Management (Department, Employee, IT Asset, Vendor)
- Security Operations (IT Asset)
- Privacy Management
- Human Resources (Department, Employee, Training Course)
- Learning Management (Employee, Training Course)
- Procurement and Contract Management (Department, Vendor, Vendor Contact)
- Board Management
- Ethics Hotline and Investigations
- Sustainability Reporting
- Workplace Safety (Employee)

Similar products: Drata, Hyperproof, LogicGate Risk Cloud, Optro, Vanta,
TeamMate Risk & Compliance, OneTrust, Onspring.

**Notes (modeling facts the build applies):**

- Compliance Incident records whether it is material and the date of that
  decision (SEC incident disclosure).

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
   Automated control monitoring, Auditor request lists, Vendor compliance
   documents, Customer security questionnaires, Compliance training records
   and 36 more. Just ask if you want to see the full list." This is
   information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Vendor risk reviews, Audits,
   Policy acknowledgments, Control testing, Risk treatment plans, Periodic
   risk assessments, Compliance incident log, IT asset inventory), and apply
   any feature choices already named in the request. Also available features
   (Policy versions and approvals, Policy exceptions, Compliance gap
   assessments, Vendor questionnaires, Corrective action plans, Evidence
   requests, User access reviews, Business continuity plans) are included
   only when the request or questionnaire chooses them.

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

   Before that response, write `grc-automations-requirements.md` for the
   included features listed under "Automations and requirements", in the
   folder you work in, or hand it to the user as a file when there is none.
   For each one: the kind, what has to happen, which entities it writes to,
   how the work is done by hand until then, and what is to be decided (the
   tool, the connection, how often). Set nothing up and ask nothing. When no
   included feature is listed there, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without the integrations and automations.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
