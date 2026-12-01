# x) Read and summarize

Traficom: Cybermeter – User guide
## Summary:

Initiate: Management decides to start the assessment, defines the target scope, and appoints a sponsor and a facilitator.

Prepare: The sponsor and facilitator narrow down the exact operating area, map out critical dependencies (systems, processes, data), pick the right specialists, and set the schedule and method (like workshops).

Conduct: The facilitator and specialists go through the self-assessment tool together and answer the questions.

Identify development activities: The facilitator analyzes the results, the team agrees on a target maturity level, and they prioritize concrete
fixes into a development plan.

Perform activities and update: The organization actually carries out the fixes and updates the assessment (recommended every 1–2 years) to track progress.

## Maturity model:

Four Maturity Indicator Levels (MIL 0–3):
Level 0 means basic requirements aren't met; Level 1 means basic stuff is done ad hoc; Level 2 means processes are documented with clear roles and resources; Level 3 means everything is policy-driven, monitored with metrics, and continuously improved.

Structure: The framework is split into 11 domains (like Risk, Access, Asset), which break down into 52 objectives (both technical cybersecurity objectives and general management objectives), which are measured by specific practices.

Scoring logic (Weakest Link & Cumulative): Each practice is rated 1–4, where 3 ("Mostly implemented") and 4 ("Completely implemented") count as passed. To reach Level 1 on an objective, you need 100% of Level 1 practices. For Levels 2 and 3, you need 100% of the previous levels plus >50% of that level's practices. Finally, a domain's overall score is equal to its lowest-scoring objective—meaning one weak spot pulls the whole domain down.

## Maturity report:

This is the detailed technical report (the R2 tab in the v2.1 spreadsheet) meant for cybersecurity specialists, risk managers, and IT leads to guide actual development work.
It displays a bar chart of all 11 domains (scored 0–3) alongside a breakdown of the exact maturity level for every single objective inside those domains, making it easy to spot which specific objective is dragging a domain's score down.

## Traficom: Kybermittari spreadsheet (Overview):

•	It is an offline Excel tool available in Finnish, Swedish, and English (you pick the language on the main KYBERMITTARI tab).

•	Each of the 11 domains has its own tab where you rate practices from 1 to 4 using dropdown menus, leave comments, and flag things for improvement.

•	It also includes an investment tab to track past and planned security spending, plus seven automated report tabs (R1–R7) that build charts and action lists based on your answers.

## a) Make-belief analysis

Scenario: NordicFreight Oy is a mid-sized Finnish logistics company. Its management has decided to assess the warehouse and dispatch operations with Kybermittari. The group is going through the ACCESS (Identity and Access Management) domain, Objective 1: Establish and Maintain Identities, practices 1c, 1d and 1h. The assessment is run as a workshop.
Participants:

Mikko – assessment facilitator and IT security specialist

Laura – HR manager (outside cybersecurity)

Antti – warehouse operations manager (outside cybersecurity)

Mikko (facilitator): "Let's start with ACCESS-1c, level 1: identities are deprovisioned, at least in an ad hoc manner, when no longer required. What happens to accounts when someone leaves?"

Laura (HR): "For office staff, I email IT on their last day and you close the accounts. That works fine."

Antti (warehouse): "Not for our seasonal and agency people. Their contracts often end on a Friday, but the paperwork reaches HR on Tuesday. Their tablet logins stay active for weeks. Sometimes they just hand their badge and PIN to the next temp."

Mikko: "Right. So it works for permanent staff but fails for a whole group of users. The guide says that if it's flawed in practice we pick 1 or 2, even if we already have a plan. It's not unimplemented, so I'll mark it 2 - Partially implemented. That also means Objective 1 stays at MIL 0 until we fix this, because level 1 needs all its practices implemented."

Laura: "Then I can fix my side. If the agencies send me contract end dates earlier, I can forward them to IT the same day."

Mikko: "Good, I'll write that down as a development item and put you as the owner. Next is ACCESS-1d, level 2: password strength and reuse restrictions are defined and enforced. On Microsoft 365 and the ERP we enforce 12-character passwords and block old ones."

Antti: "True for the ERP. But the old barcode scanners on the loading dock still use a shared 4-digit passcode, because the Windows CE software can't take anything longer."

Mikko: "Good catch. The main systems follow the rule and only that one legacy exception doesn't, so I'll go with 3 - Mostly implemented and add a comment about the dock scanners."

Mikko: "Last one for now is ACCESS-1h, level 2: stronger credentials or multifactor authentication for higher-risk access, such as admin accounts, shared accounts and remote access. Everyone who works remotely uses Microsoft Authenticator for VPN and email, and all IT admin accounts have MFA too."

Laura: "Yes, even I had to set it up last month. So that's a 4, right?"

Antti: "Hang on. The list says shared accounts as well. The dock scanner passcode is shared by everyone on the shift, and it has no MFA or anything stronger."

Mikko: "You're right, I missed that. The remote and admin side is solid, but the shared scanner login is exactly the kind of higher-risk access this practice is about. I'll change it to 3 - Mostly implemented. It's the same root cause as 1d, so replacing the scanners fixes both."

Decision: Laura will get contract end dates from the agencies to IT on the same day. Antti will request a budget from management to replace the dock scanners. Mikko will update the spreadsheet and plan a re-assessment once those two actions are done.

<img width="992" height="555" alt="image" src="https://github.com/user-attachments/assets/3b2b2dc2-d6f5-48e2-a3e6-98919e123efc" />

https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fterokarvinen.com%2Fkybermittari%2Ffiles%2FKybermittarin%2520arviointity%25C3%25B6kalu_v2.1_20230829.xlsx&wdOrigin=BROWSELINK

## b) Kybermittari useful or useless

How Kybermittari can be really useless

Solo checkbox exercise: As Tero Karvinen points out, "Spreadsheets don't think". If one IT manager sits alone in a room and clicks through all 300+ questions just to get a green chart for the board, the tool becomes pure "security theater". They won't know how HR, procurement, or warehouse staff actually work in reality.

Overly broad scope: Trying to assess a massive, multi-department corporation in a single spreadsheet makes the answers meaningless because one department might be at Level 3 while another is at Level 0.

Shelfware: Doing the assessment once, looking at the bar chart, and never actually creating a budgeted development plan or re-assessing a year later wastes everyone's time.

Excel fatigue: It is a giant, complex Excel sheet with hundreds of rows. Without a good facilitator keeping people focused on the scope, participants easily get bogged down debating semantics.

How Kybermittari can be really usefull

•	Breaking silos across the company: When used properly in workshops with HR, management, procurement, and IT together, it forces people who rarely talk to understand how their daily work affects security (e.g., HR realizing a slow termination email creates a cyber risk).

•	Exposing "giant fence, open door" gaps: Because the scoring model uses the lowest objective score to rate a domain, you can't hide a massive foundational flaw (like unrevoked temp accounts) behind expensive firewalls or fancy monitoring tools.

•	Justifying budget to management: Management doesn't always understand technical jargon, but showing them the R1 Management Report or comparing current scores against Finnish industry benchmarks gives CISOs concrete proof of where money is needed.

•	Free and standardized: Because Traficom provides it for free and maps it to international frameworks (NIST CSF and C2M2), even small companies without massive consulting budgets get a structured, credible roadmap.

## c) Competition

1. ISO/IEC 27001 (Information Security Management System - ISMS)

•	What it is: The global gold-standard framework and certifiable standard for managing information security.

•	Benefits over Kybermittari: You can get officially audited and certified by an accredited third party, which is sometimes often legally or contractually required when winning big international B2B deals. It also has massive global recognition outside Finland.

•	Downsides compared to Kybermittari: It is expensive (buying the standard, hiring auditors, paying for certification) and very heavy on documentation. Unlike Kybermittari, it is binary (you either comply/pass the audit or you don't), whereas Kybermittari gives you a gradual 0–3 maturity roadmap and free Finnish peer benchmarking. 

2. Katakri (Information Security Auditing Tool for Authorities)

•	What it is: A Finnish national security auditing criteria framework maintained by the National Security Authority (Ministry for Foreign Affairs) used primarily when companies handle classified government information or work with defense/security authorities.

•	Benefits over Kybermittari: It is specifically tailored to strict Finnish national security laws and physical/personnel security requirements for handling classified material (Suojaustasot IV–I), making it much more rigorous for government contractors.

•	Downsides compared to Kybermittari: Katakri is an auditing checklist, not a continuous capability maturity model. It tells you the strict minimum security controls required to pass an authority inspection, whereas Kybermittari is designed to help regular businesses and critical infrastructure organizations gradually improve their operational maturity at their own pace without the pressure of a pass/fail government audit.


## Ref:

https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf

https://terokarvinen.com/kybermittari/





