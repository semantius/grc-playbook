---
name: grc-playbook
description: >-
  Build a free Governance, Risk, and Compliance (GRC) module on Semantius.
  Also use for requests to build risk register, compliance management, policy
  management or internal audit systems, in any wording. Typical entities:
  Controls, Departments, Risks, Control Mappings, Frameworks, Requirements,
  Policies, Evidence, Issues, Vendors, Vendor Assessments, Audits, Control
  Tests, Policy Acknowledgments, Employees, Risk Assessments, Risk Treatment
  Plans, Policy Versions, Incidents. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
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

- Control library. Describe each control once, with an owner, a department,
  a category and how often it runs. Entities: Controls, Departments. Enums:
  Control Category, Control Frequency, Control Type.
- Risk register. Record the risks of the organization with a category, an
  owner, a rating and a status. Entities: Risks, Departments. Enums: Impact
  Level, Likelihood Level, Risk Category.
- Compliance frameworks. Keep the laws, standards and contracts to follow
  with their requirements, and show which control meets which requirement and
  how fully. Entities: Control Mappings, Frameworks, Requirements, Controls.
- Policies. Keep every policy with owner, category, status and next review
  date. Entities: Policies. Enums: Policy Category.
- Evidence collection. Keep the proof that a control runs, with its date,
  period covered and expiration. Entities: Evidence, Controls.
- Issues. Record every gap, audit finding and control failure in one list
  with a source, severity, owner and due date, and follow it until it is
  closed. Entities: Issues. Enums: Issue Severity, Issue Source.

**Common:**

- Vendor assessments. Keep the vendors that carry risk, review each one
  before use and again on a schedule, and record the rating and decision.
  Entities: Vendors, Vendor Assessments. Enums: Data Classification, Vendor
  Category, Vendor Risk Tier.
- Audits. Record each internal and external audit with its scope, period,
  auditor, result and findings. Entities: Audits, Frameworks, Issues. Enums:
  Audit Type.
- Control tests. Test whether a control is well designed and works, and keep
  the result. Entities: Control Tests, Controls, Evidence.
- Policy acknowledgments. Record which employee read and accepted which
  policy and when. Entities: Policy Acknowledgments, Employees, Policies.
- Risk assessments. Rate the same risk again on each review date and keep
  the earlier ratings next to the latest. Entities: Risk Assessments, Risks.
  Enums: Impact Level, Likelihood Level.
- Risk treatment plans. Plan how a risk is reduced, accepted, transferred or
  avoided, with approval, cost and due date. Entities: Risk Treatment Plans,
  Risks. Enums: Risk Response.
- Policy versions. Keep each version of a policy with its changes, approver
  and effective date. Entities: Policy Versions, Policies.
- Incidents. Record security, privacy and compliance incidents with
  severity, impact, cause and what was learned. Entities: Incidents. Enums:
  Incident Type.

**Also available:**

- Asset inventory. Keep the systems, data stores and devices that risks and
  controls apply to, with owner and sensitivity. Entities: Assets. Enums:
  Asset Type, Data Classification.
- Risk and control mapping. Link each risk to the controls that reduce it
  and rate how much each control helps. Entities: Risk Controls, Controls,
  Risks.
- Corrective actions. Split the fix of an issue into actions with their own
  owner, due date and check. Entities: Corrective Actions, Issues.
- Compliance assessments. Check the organization against every requirement
  of a framework at a date and keep the result per requirement. Entities:
  Compliance Assessments, Requirement Results, Frameworks, Requirements.
- Access reviews. Check on a schedule who has access to a system and record
  keep or remove for each person. Entities: Access Review Items, Access
  Reviews, Assets, Employees.
- Policy exceptions. Request, approve and end a time-limited exception to a
  policy or a control. Entities: Policy Exceptions, Controls, Policies.
- Vendor questionnaires. Send vendors a standard set of questions and keep
  and judge their answers. Entities: Questionnaire Questions, Questionnaire
  Templates, Vendor Answers, Vendor Questionnaires, Vendor Contacts, Vendors.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Evidence requests. Entities: Controls, Evidence, Evidence Requests.
- Vendor documents. Entities: Vendor Documents, Vendors.
- AI systems. Entities: AI Systems.
- Audit requests. Entities: Audit Requests, Audits, Evidence.
- Customer security questionnaires. Entities: Approved Answers, Customer
  Questionnaires, Customer Questions, Customers.
- Evidence shared by several controls. Entities: Control Evidence Links,
  Controls, Evidence.
- Business continuity plans. Entities: Business Continuity Plans, Business
  Processes.
- Business processes. Entities: Business Processes, Departments.
- Audit plans. Entities: Audit Plans, Auditable Areas, Audits.
- Compliance training. Entities: Employees, Training Completions, Training
  Courses.
- Control attestations. Entities: Control Attestations, Controls.
- Regulatory filings. Entities: Regulatory Filings.
- Test procedures. Entities: Control Tests, Controls, Test Procedures.
- Document access requests. Entities: Customers, Document Access Requests.
- Business impact analysis. Entities: Business Impact Analyses, Business
  Processes.
- Continuity exercises. Entities: Business Continuity Plans, Continuity
  Exercises.
- Risk acceptances. Entities: Risk Acceptances, Risks.
- Audit workpapers. Entities: Audit Procedures, Audits, Workpapers.
- Governance committees. Entities: Committee Decisions, Committee
  Meetings, Committee Members, Committees.
- Key risk indicators. Entities: Indicator Readings, Key Risk Indicators,
  Risks.
- Multiple risk registers. Entities: Risk Registers, Risks.
- Regulatory changes. Entities: Frameworks, Regulatory Changes,
  Requirements.
- Conflict of interest disclosures. Entities: Disclosures, Employees.
- Business objectives. Entities: Objective Risks, Objectives, Risks.
- Control scopes. Entities: Control Implementations, Controls, Scopes.
- Incident notifications. Entities: Incident Notifications, Incidents.
- Risk appetite statements. Entities: Risk Appetite Statements.
- Compliance scopes. Entities: Frameworks, Scopes.
- Investigation cases. Entities: Investigation Cases.
- Risk templates. Entities: Risk Templates.
- Control certifications. Entities: Control Certifications, Controls.
- Licenses and permits. Entities: Licenses.
- Sample testing. Entities: Control Tests, Test Samples.
- Vendor review criteria. Entities: Vendor Assessments, Vendor Criteria
  Ratings, Vendor Review Criteria, Vendors.
- Loss events. Entities: Loss Events, Risks.
- Fourth parties. Entities: Fourth Parties, Vendors.
- Vendor engagements. Entities: Vendor Assessments, Vendor Engagements,
  Vendors.
- Audit staffing. Entities: Audit Assignments, Audits.
- Risk quantification. Entities: Risk Quantifications, Risks.
- AI reviews. Entities: AI Reviews, AI Systems.
- Filing requirements. Entities: Filing Requirements, Regulatory Filings.
- Process dependencies. Entities: Assets, Business Processes, Process
  Dependencies.
- Trust center documents. Entities: Trust Center Documents.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Privacy management
- Security operations (Assets)
- Learning management (Employees)
- Procurement and contract management (Departments, Vendor Contacts,
  Vendors)
- Ethics hotline and investigations
- Board management
- Human resources (Departments, Employees)
- Sustainability reporting
- Business continuity management
- Identity and access management
- Environment, health and safety

Similar products: Drata, Hyperproof, LogicGate Risk Cloud, Optro, Vanta,
TeamMate Risk & Compliance, OneTrust, Onspring.

**Notes (modeling facts the build applies):**

- A duty from a law or contract is a Requirement of the Framework that
  stands for that law or contract, with its own owner.
- The agency behind a law is the issuing body of its Framework.
- Incident records the date it was judged material (SEC incident
  disclosure).
- Incident records the dates the affected people and the authorities were
  notified (breach notification laws).
- Compliance Assessment records the date of the yearly affirmation (CMMC
  defense contractor rule).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Framework content updates (Control Mappings, Frameworks, Requirements):
  Load the requirements of standards and laws from a maintained content
  library and update them when a new version appears.
- Employee sync (Employees): Bring in current employees and their
  departures from the HR or identity system.
- Automatic evidence collection (Controls, Evidence): Collect proof on a
  schedule from connected cloud, identity, code and HR systems.
- Automated control monitoring (Control Tests, Controls): Run tests
  against connected systems on a schedule and record whether a control
  passes.
- Account import for access reviews (Access Review Items, Assets): Fetch
  the current user accounts and roles from connected systems when an access
  review starts.
- Draft questionnaire answers with AI (Approved Answers, Customer
  Questions): Read a customer's questionnaire and draft answers from
  approved answers and policies.
- Ticket sync (Corrective Actions, Issues): Create and update tickets in a
  system such as Jira for issues and corrective actions, and bring the
  status back.
- Anonymous hotline intake (Investigation Cases): Take reports by web page
  or phone from people who stay anonymous and let the investigator reply to
  them.
- Vendor questionnaire portal (Vendor Answers, Vendor Documents, Vendor
  Questionnaires): Let a vendor without an account answer a questionnaire
  and upload documents on a secure page.
- Vendor discovery (Vendors): Find vendors in use from sign-in and
  spending data and propose them for the vendor list.
- AI review of evidence (Controls, Evidence): Compare a piece of evidence
  with what the control requires and suggest whether it is enough.
- Asset import (Assets): Bring systems, devices and cloud resources in
  from the tools that manage them.
- Public trust page (Controls, Frameworks, Policies): Publish
  certifications, policies and control status on a web page for customers.
- Risk content library (Risks): Load typical risks supplied with the
  product, so that the team picks from them.
- Training completion import (Employees, Evidence): Bring in completed
  security and compliance training from the training provider as evidence.
- Vendor report analysis (Vendor Assessments, Vendor Documents): Read
  vendor reports and answers with AI and point out gaps for the reviewer.
- Regulatory news feed (Regulatory Changes): Bring in new and changed
  rules from a regulatory content provider.
- Vendor security ratings (Vendors): Bring in outside security ratings of
  vendors from a rating service.
- Vendor document collection (Vendors): Fetch a vendor's audit reports and
  certificates from its public trust center.
- Loss simulation (Risk Quantifications): Calculate the range of possible
  losses from the estimates of a risk scenario by running it thousands of
  times.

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
   Evidence requests, Vendor documents, AI systems, Audit requests, Customer
   security questionnaires and 38 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Vendor assessments, Audits,
   Control tests, Policy acknowledgments, Risk assessments, Risk treatment
   plans, Policy versions, Incidents), and apply any feature choices already
   named in the request. Also available features (Asset inventory, Risk and
   control mapping, Corrective actions, Compliance assessments, Access
   reviews, Policy exceptions, Vendor questionnaires) are included only when
   the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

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

   Before that response, write `grc-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
