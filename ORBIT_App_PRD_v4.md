 

| ORBIT AI Transformation Platform Product Requirements Document |
| :---: |

 

| Version 1.0 — MVP | Date 2025 | Owner OrbitumAI |
| :---: | :---: | :---: |

 

| Tech Stack Cursor  ·  Next.js  ·  Supabase  ·  Claude AI  ·  Claude Code  ·  Resend  ·  Cal.com |
| :---: |

 

| Product Tagline Run your first ORBIT session in 5 minutes. Get a custom AI brief for your business. Book your deep diagnostic and start your AI transformation. |
| :---- |

# **1\. Product Vision & Strategic Context**

## **1.1 The Problem**

88% of business leaders know AI matters. Only 8% have the clarity to act. The gap is not technology — it is leadership. Non-technical founders and SMB executives cannot afford enterprise consulting, cannot evaluate vendor promises, and have no framework to convert AI curiosity into measurable business results.

The ORBIT Platform solves this with a guided, AI-powered assessment that delivers a custom transformation roadmap in under 5 minutes — free. It then converts the most qualified leads into ORBIT Diagnostic bookings, which are the primary revenue event for OrbitumAI consulting.

## **1.2 Product Vision Statement**

| Vision ORBIT is the AI transformation operating system for non-technical business leaders in the $1M–$1B revenue range. It turns AI curiosity into a custom roadmap — and turns that roadmap into a booked consulting engagement. |
| :---- |

 

## **1.3 Strategic Positioning**

| Dimension | Position |
| :---- | :---- |
| **Category** | AI Readiness Assessment \+ Transformation Platform |
| **Primary Analogy** | "HubSpot" for AI Transformation — structured, guided, lead-generating |
| **Target Revenue Band** | SMB: $1M – $1B annual revenue across all industries |
| **Business Model** | Free lead magnet → Consulting booking (no SaaS subscription at MVP) |
| **Phase 1 Goal** | 500 completed ORBIT Spark sessions → 25 ORBIT Diagnostic bookings in 90 days |

 

## **1.4 The ORBIT Framework (Product DNA)**

Every feature, screen, and data field in this product maps to one of the five ORBIT steps:

| Step | Name | What the App Captures | Output Generated |
| ----- | :---- | :---- | :---- |
| **O** | **Outcome** | Target business result — specific, measurable, time-bound | Restated & sharpened outcome statement |
| **R** | **Revenue Lever** | Acquire / Retain / Expand selection | Lever confirmation \+ industry-specific insight |
| **B** | **Bottleneck** | The single workflow constraint blocking the outcome | Root-cause bottleneck diagnosis |
| **I** | **Implement** | Industry \+ company size \+ AI maturity context → determines Implementation Layer (1/2/3) | Implementation Layer recommendation (L1/L2/L3) \+ ready-to-use AI prompt |
| **T** | **Track** | Implicit from all inputs | 3 specific metrics with baselines and targets |

# **2\. Target Users & Personas**

## **2.1 Primary Persona — The AI-Overwhelmed SMB Leader**

| Attribute | Detail |
| :---- | :---- |
| **Name / Title** | Alex — CEO, Founder, or VP of a $5M–$100M business |
| **Observer-to-Operator Stage** | Stage 3: AI Overwhelmed (ORBIT's primary entry point) |
| **Pain Point** | Knows AI matters. Has tried ChatGPT. Has no strategic clarity. Is afraid of wasting money on the wrong thing. |
| **Goal** | One clear AI initiative that creates measurable business results within 90 days |
| **Motivation** | Competitive pressure, internal team expectations, revenue plateau |
| **What Success Looks Like** | A clear outcome, a named bottleneck, one AI use case deployed and measured |
| **Entry to Platform** | LinkedIn post, referral, website visit, speaking event |
| **Conversion Path** | Completes Spark Session → reads brief → books ORBIT Diagnostic |

 

## **2.2 Secondary Personas**

| Persona | Industry/Role | Primary Use | Expected Conversion |
| :---- | :---- | :---- | :---- |
| **Corporate Exec in Transition** | VP Sales, VP Finance, Program Director | Validate AI strategy before pitching internally | ORBIT Diagnostic → Accelerator |
| **Professional Services Founder** | Consulting, Law, Accounting, Agency | Identify AI leverage for delivery efficiency | ORBIT Diagnostic → Retainer |
| **Operations Leader** | Manufacturing, Healthcare, Logistics | Eliminate manual workflow bottlenecks | ORBIT Diagnostic → Sprint |
| **Growth-Stage Founder** | SaaS, E-Commerce, Retail | Scale acquisition and retention with AI | ORBIT Diagnostic → Accelerator |

# **3\. Product Architecture & Tier Design**

## **3.1 Two-Tier Product Model**

The platform operates two distinct product tiers with a clear conversion path between them. There is no SaaS subscription model at MVP stage.

 

| ORBIT SPARK | ORBIT DEEP DIAGNOSTIC |
| ----- | ----- |
| Free · No login · 5 minutes | Booking-gated · 90-minute session · $2,500–$5,000 |
| 5-step custom form built in Next.js — fully branded Claude AI generates custom Spark Brief Displays instantly on results screen Email copy sent via Resend 4 report sections included One ready-to-use AI prompt 3 tracking metrics Locked sections visible as teaser CTA → book ORBIT Diagnostic via Cal.com | 20-question deep assessment — custom Next.js form, questions from Supabase Claude AI generates full 12-section report Displayed on web \+ emailed as PDF via Resend AI Readiness Score across 5 dimensions AI Maturity Radar Chart Industry Benchmark Analysis Competitor AI Strategy Insights Top 5 AI Use Cases (prioritized by ROI) 90-Day ORBIT Roadmap with GUARD Rails Technology Stack Recommendations Org Capability Map |

 

## **3.2 The GUARD Rails Framework**

The GUARD Rails appear in the paid Deep Diagnostic as a governance layer within the 90-Day Roadmap. GUARD stands for:

 

| Letter | Stands For | Definition in ORBIT Context |
| ----- | :---- | :---- |
| **G** | **Governance** | Who owns AI decisions in the organization — named role, clear authority |
| **U** | **Use Case Boundaries** | What the AI is permitted and not permitted to do — defined before build |
| **A** | **Accountability** | Who measures outcomes — the tracking owner by name and review cadence |
| **R** | **Risk Thresholds** | The conditions that trigger a human review or override of AI output |
| **D** | **Data Rules** | What data feeds the AI — sources, access permissions, and quality standards |

# **4\. User Flows & Screen Architecture**

## **4.1 Free Tier — ORBIT Spark Flow**

The Spark flow is a linear, no-login, 5-step form built entirely in Next.js. Each step saves progress directly to Supabase — meaning leads are captured even if the user drops off before generating their brief.

 

| Screen | Screen Name | User Action | System Action |
| ----- | :---- | :---- | :---- |
| **1** | **Welcome / Landing** | User reads headline, clicks 'Start My ORBIT Session' | Next.js page loads, new sessionId generated, blank session row created in Supabase |
| **2** | **O — Outcome** | Enters target business outcome, selects industry \+ company size | On 'Next': POST to /api/spark/step — upserts progress to Supabase sessions table |
| **3** | **R — Revenue Lever** | Selects Acquire / Retain / Expand | On 'Next': progress saved to Supabase. Lead recoverable from this point. |
| **4** | **B — Bottleneck** | Describes primary workflow constraint | On 'Next': progress saved to Supabase |
| **5** | **Email Capture** | Enters first name \+ business email, reviews session summary | Email saved to Supabase leads table immediately on entry — lead captured before generation |
| **6** | **Submit & Generate** | Clicks 'Generate My ORBIT Brief' | POST to /api/spark/generate → scoring algorithm runs → Claude AI called → JSON response stored in Supabase sessions table |
| **7** | **Loading Screen** | Watches animated loading sequence (4–8 seconds) | Claude AI generates structured JSON brief |
| **8** | **Results Screen** | Reads full ORBIT Spark Brief on screen | Resend sends email copy; Supabase logs session; results rendered from Supabase |
| **9** | **Upgrade Teaser** | Sees locked sections, reads diagnostic offer | CTA renders Cal.com booking link |
| **10** | **Booking** | Clicks 'Book ORBIT Diagnostic' | Cal.com opens in new tab; Supabase logs click event |

 

## **4.2 Paid Tier — ORBIT Deep Diagnostic Flow**

The Deep Diagnostic is triggered after a Cal.com booking is confirmed. A unique intake link is emailed to the client. The 20-question form is built in Next.js and served from /intake/\[token\]. All questions are stored in Supabase and rendered dynamically. Claude AI generates the full report asynchronously and emails the PDF via Resend.

 

| Step | Action | System |
| ----- | :---- | :---- |
| **1** | Client books ORBIT Diagnostic via Cal.com | Cal.com sends confirmation email; triggers Supabase record creation via Cal.com webhook |
| **2** | Client receives intake form link | Resend sends automated pre-session email with unique URL: /intake/\[secure-token\] |
| **3** | Client completes 20-question intake form | Custom Next.js form at /intake/\[token\]. Answers submitted directly to /api/diagnostic/submit. Responses stored in Supabase diagnostics table. |
| **4** | Consultant reviews intake in Admin Dashboard | Admin dashboard reads from Supabase; consultant sees all responses before session |
| **5** | Post-session: report generation triggered | Consultant clicks 'Generate Report' in Admin → Next.js calls Claude AI with full prompt context |
| **6** | Claude AI generates 12-section report | Structured JSON response stored in Supabase \`reports\` table |
| **7** | PDF generated and sent to client | Next.js renders report to PDF; Resend sends to client email with download link |
| **8** | Client views report on web dashboard | Authenticated report view at unique URL (no login required — token-based access) |

# **5\. Feature Specifications**

## **5.1 Spark Form — Next.js (Free Tier, 5 Steps)**

| Q\# | Field Name | Input Type | Validation | Passed to Claude |
| ----- | :---- | :---- | :---- | :---- |
| **Q1** | **Target Outcome** | Long text | Required, min 20 chars | Yes — primary prompt input |
| **Q2** | **Industry** | Dropdown (11 options \+ Other) | Required | Yes — for industry-specific insight |
| **Q3** | **Company Size** | Dropdown (5 bands) | Required | Yes — for maturity calibration |
| **Q4** | **Revenue Lever** | 3-option visual select | Required | Yes — determines lever analysis |
| **Q5** | **Primary Bottleneck** | Long text | Required, min 20 chars | Yes — primary diagnostic input |
| **Q6** | **First Name** | Short text | Required | Yes — personalizes brief |
| **Q7** | **Business Email** | Email | Required, valid format | Yes — for Resend delivery \+ Supabase logging |

 

## **5.2 Deep Diagnostic Form — Next.js \+ Supabase (Paid, 20 Questions)**

The 20 questions are grouped into 5 blocks, directly mapping to the ORBIT AI Readiness Scorecard categories:

 

| Block | Questions | Covers |
| :---- | ----- | :---- |
| **A — Business Foundation** | **Q1–Q3** | Revenue model, primary growth constraint, current tech stack maturity (self-score) |
| **B — AI Readiness** | **Q4–Q8** | Leadership AI literacy, data quality & accessibility, process documentation maturity, current AI tool usage, budget/timeline readiness (all scored 1–5) |
| **C — ORBIT Mapping** | **Q9–Q13** | Top 3 business priorities ranked, revenue levers active, primary bottleneck workflow, team change readiness, governance/risk concerns |
| **D — Competitive Context** | **Q14–Q16** | Primary competitors named, perceived AI gap vs competitors, industry segment (for benchmark generation) |
| **E — Goals & Constraints** | **Q17–Q20** | 90-day success definition, budget range for AI investment, internal champion identified, previous AI attempts and what failed |

 

## **5.3 AI Readiness Scoring Algorithm**

The scoring algorithm runs on the server (Next.js API route) before Claude AI is called, using responses from Block B of the Deep Diagnostic form. This ensures the readiness score is calculated deterministically, not hallucinated.

 

| Category | Questions | Max Score | Scoring Method |
| :---- | ----- | ----- | :---- |
| Revenue & Business Clarity | Q1+Q2+Q3 | **15 pts** | Scale responses mapped to 1–5 per question |
| Data & Process Readiness | Q4+Q5+Q6+Q7 | **20 pts** | Self-score 1–5 per dimension |
| People & Org Readiness | Q8+Q9+Q10 | **15 pts** | Scale responses mapped to 1–5 |
| Current AI Usage | Q11+Q12 | **10 pts** | Usage frequency and sophistication |
| Budget & Timeline | Q13+Q14 | **10 pts** | Investment range and urgency signals |
| **TOTAL** | All | **70 pts** | Sum → Tier (Not Ready / Early / Developing / Ready / Advanced) |

# **6\. Report Specifications**

## **6.1 ORBIT Spark Brief — 4 Sections (Free)**

| \# | Section | Content Generated by Claude AI |
| ----- | :---- | :---- |
| **1** | **Restated Outcome** | 2–3 sentences. Sharpens the user's stated outcome, adds commercial specificity, confirms why it matters in their industry. |
| **2** | **AI Readiness Indicator** | Calculated score (not AI-generated). Displayed as a numeric score /70 with tier label and one-line interpretation. |
| **3** | **Revenue Lever Analysis** | 2–3 sentences. Confirms lever selection, explains why it's correct for their outcome, adds one industry-specific insight. |
| **4** | **Bottleneck Diagnosis** | 3–4 sentences. Diagnoses the bottleneck type (data/decision/workflow/capacity), explains the root cause, names what AI can target. |
| **5** | **Your Ready-to-Use AI Prompt** | Full ORBIT Implement layer output. Includes: Implementation Layer recommendation (Layer 1 / 2 / 3), ready-to-use AI prompt (Role \+ Context \+ Bottleneck \+ Task \+ Output Format), and BUILD/PITCH taste CTA. Copy-paste ready for Claude or ChatGPT. |
| **6** | **3 Tracking Metrics** | Three specific metrics with: metric name, baseline question, and 90-day target. Mapped to their revenue lever. |
| **7** | **Recommended Next Step** | 2 sentences driving to ORBIT Diagnostic booking. References their specific bottleneck and industry. |

 

## **6.2 Full AI Transformation Report — 12 Sections (Paid)**

| \# | Section | Content | Source |
| ----- | :---- | :---- | :---- |
| **1** | **Executive Summary** | 3–5 paragraph strategic overview of the company's AI position, top 3 priorities, and recommended path | Claude AI |
| **2** | **AI Readiness Score** | Full 5-dimension breakdown with scores, tier designation, and detailed gap narrative | Scoring algorithm \+ Claude AI narrative |
| **3** | **Current State Analysis** | Detailed assessment of current AI maturity across operations, data, team, and culture | Claude AI from form inputs |
| **4** | **AI Maturity Radar Chart** | Visual radar chart showing scores across 5 readiness dimensions | Frontend JS chart (Recharts) from scored data |
| **5** | **Industry Benchmark** | How the company's readiness compares to industry average and top quartile | Claude AI with industry context |
| **6** | **Competitor AI Strategy Insights** | Named competitor analysis — what AI capabilities their competitors are likely deploying | Claude AI with competitor names from form |
| **7** | **Gap Analysis** | Top 3 gaps between current state and AI-ready state, each with root cause and priority score | Claude AI |
| **8** | **Recommended AI Use Cases** | Top 5 prioritized AI use cases with: use case name, revenue lever, effort score, ROI estimate, and first action | Claude AI |
| **9** | **Org Capability Map** | Who in the org needs to be involved in AI — by role, readiness level, and development need | Claude AI |
| **10** | **AI Roadmap \+ GUARD Rails** | Phased 90-day roadmap with GUARD governance framework embedded at each phase | Claude AI |
| **11** | **90-Day Action Plan** | Week-by-week action plan with owner, tool, and success metric for each action | Claude AI |
| **12** | **Tech Stack Recommendations** | 3–5 specific AI tools recommended for their use cases with rationale and integration notes | Claude AI |

# **7\. Technology Stack Architecture**

## **7.1 Stack Overview**

This is a no-backend-complexity stack. Every tool is chosen for no-code friendliness, fast deployment via Cursor, and direct integration without middleware like n8n.

 

| Layer | Tool | Role in ORBIT Platform |
| :---- | :---- | :---- |
| **Frontend \+ Framework** | **Next.js (via Cursor)** | App shell, routing, API routes, results rendering, report display pages |
| **Form Rendering** | **Next.js \+ React Hook Form** | All user-facing forms — Spark (5 steps) and Deep Diagnostic (20Q). Questions for Diagnostic loaded from Supabase questions table. Spark steps hardcoded in Next.js components. Zod schema validation on every step. |
| **AI Engine** | **Claude AI (Anthropic API)** | Generates all ORBIT Spark Briefs and Deep Diagnostic reports. Called from Next.js API routes using structured prompts. |
| **AI Development** | **Claude Code** | Used in Cursor to build, debug, and iterate on all code. Acts as pair programmer throughout the build. |
| **Database** | **Supabase** | Stores all leads, sessions, form responses, generated reports, and booking events. Primary data layer. |
| **Email Delivery** | **Resend** | Sends Spark Brief confirmation email, Deep Diagnostic pre-session intake link, and full report PDF email. |
| **Booking** | **Cal.com** | Handles all ORBIT Diagnostic booking. Webhook fires to Supabase on confirmation to create client record. |
| **Hosting** | **Vercel (via Cursor)** | Deploys Next.js app. Zero-config, instant deploys from Cursor. |
| **PDF Generation** | **React-PDF or Puppeteer** | Server-side PDF rendering of the full 12-section report for email delivery. |
| **Auth (Admin only)** | **Supabase Auth** | Simple email/password auth for admin dashboard access only. No user auth required for free tier. |

 

## **7.2 Data Flow Architecture**

The entire data flow runs through Next.js API routes — no middleware, no n8n, no external orchestration layer.

 

| SPARK FLOW — Data Path 1\. User opens /assessment/spark in Next.js  →  2\. sessionId generated, blank row created in Supabase  →  3\. User completes each step — each 'Next' click POSTs to /api/spark/step (upsert to Supabase)  →  4\. Email captured at Step 5 — lead saved immediately  →  5\. 'Generate' click POSTs to /api/spark/generate  →  6\. Scoring algorithm runs on server  →  7\. Claude AI called with structured prompt  →  8\. JSON response stored in Supabase sessions table  →  9\. Redirect to /results/\[sessionId\]  →  10\. Results page rendered from Supabase  →  11\. Resend sends email copy  →  12\. Cal.com booking link displayed |
| :---- |

 

| DEEP DIAGNOSTIC FLOW — Data Path 1\. Cal.com booking confirmed  →  2\. Cal.com webhook fires to /api/booking  →  3\. Supabase creates client record \+ unique intake token  →  4\. Resend sends intake link: /intake/\[token\]  →  5\. Client opens custom Next.js intake form — questions loaded from Supabase questions table  →  6\. Each section saves progress to Supabase on 'Next' click  →  7\. Final submit POSTs to /api/diagnostic/submit  →  8\. Scoring algorithm runs on server  →  9\. Full responses stored in Supabase diagnostics table  →  10\. Admin triggers report generation from dashboard  →  11\. Claude AI generates full 12-section JSON  →  12\. Report stored in Supabase reports table  →  13\. PDF generated server-side  →  14\. Resend delivers PDF to client |
| :---- |

 

## **7.3 Supabase Database Schema**

| Table | Key Fields |
| :---- | :---- |
| **leads** | id, email, first\_name, industry, company\_size, created\_at, source, status (new/contacted/booked/converted) |
| **sessions** | id, lead\_id, outcome\_text, revenue\_lever, bottleneck\_text, readiness\_score, brief\_json, created\_at, email\_sent\_at |
| **bookings** | id, lead\_id, cal\_booking\_id, booking\_date, session\_type, status (pending/confirmed/completed/cancelled), created\_at |
| **diagnostics** | id, booking\_id, lead\_id, form\_responses\_json, readiness\_score\_breakdown\_json, created\_at |
| **reports** | id, diagnostic\_id, lead\_id, report\_json, pdf\_url, sent\_at, viewed\_at, created\_at |
| **admin\_events** | id, event\_type, lead\_id, metadata\_json, created\_at |

# **8\. Admin Dashboard**

## **8.1 Purpose**

The Admin Dashboard is a private, auth-protected page within the Next.js app. It gives you — the consultant — real-time visibility into every lead, session, booking, and report. It is not a user-facing product; it is your operations command center.

## **8.2 Admin Dashboard Modules**

| Module | What It Shows | Actions Available |
| :---- | :---- | :---- |
| **Lead Pipeline** | All leads in Supabase with status: New / Contacted / Booked / Converted | Update status, add notes, view session data |
| **Session Feed** | All completed Spark sessions — outcome, lever, bottleneck, score, email | View full brief, resend email, mark as followed up |
| **Booking Manager** | All Cal.com bookings pulled from Supabase — date, client, status | Mark completed, trigger diagnostic intake email |
| **Diagnostic Responses** | All completed 20Q forms — responses, readiness score breakdown | View responses, trigger report generation |
| **Report Generator** | One-click trigger to generate full 12-section report for a client | Generate report, preview, approve, send PDF |
| **Analytics Overview** | Sessions started, completed, conversion rate, bookings this week | Filter by date range, export to CSV |
| **Email Logs** | All Resend delivery events — sent, opened, clicked | Resend failed emails, view email content |

 

## **8.3 Admin Tracking Metrics (Weekly Review — Every Friday)**

| Metric | Target | Source |
| :---- | ----- | :---- |
| **Sessions started per week** | **50+** | Supabase sessions table count |
| **Sessions completed per week (completion rate)** | **35+ (70%)** | Sessions with brief\_json not null |
| **Email captures per week** | **35+** | Leads table, created\_at filter |
| **Booking CTA clicks per week** | **7+** | Admin events table, event\_type \= 'booking\_click' |
| **ORBIT Diagnostic bookings per week** | **2+** | Bookings table, status \= confirmed |
| **Booking conversion rate (sessions → bookings)** | **5%** | Bookings / sessions completed |
| **Report generation turnaround** | **\<48 hours** | report created\_at vs booking completed\_at |

# **9\. Email Specifications (Resend)**

## **9.1 Email Flows**

| Email ID | Trigger | Recipient | Subject Line | Content |
| ----- | :---- | :---- | :---- | :---- |
| **E1** | Spark form submitted | Lead | *Your ORBIT Spark Brief is ready* | Full brief text, booking CTA button, OrbitumAI branding |
| **E2** | Booking confirmed (Cal.com webhook) | Client | *Next step: Complete your ORBIT Intake before our session* | Intro paragraph \+ unique intake form link (/intake/\[token\]) \+ session date/time reminder \+ estimated completion time (8 minutes) |
| **E3** | Diagnostic form completed | You (admin) | *New ORBIT Diagnostic intake received — \[Client Name\]* | Summary of responses \+ link to admin dashboard |
| **E4** | Report generated | Client | *Your ORBIT AI Transformation Report is ready* | Brief executive summary \+ PDF download link \+ web view link \+ booking CTA for Accelerator |
| **E5** | Follow-up sequence (Day 3 post-Spark) | Lead (no booking yet) | *A quick thought on your \[industry\] bottleneck* | Personalized 2-paragraph follow-up referencing their lever \+ bottleneck \+ soft CTA |

 

## **9.2 Cal.com Configuration**

| Setting | Configuration |
| :---- | :---- |
| **Event Type** | ORBIT Diagnostic — 20-minute Discovery Call (free) \+ 90-minute Diagnostic Session (paid) |
| **Booking Questions** | Company name, industry, annual revenue range (to pre-qualify) |
| **Confirmation Email** | Custom message explaining what to expect. Note: full intake form link delivered via Resend (E2 email), not Cal.com confirmation. |
| **Webhook** | POST to /api/booking on confirmation — creates Supabase record, triggers E2 email via Resend |
| **Calendar Integration** | Google Calendar sync for availability management |
| **Buffer Time** | 30 minutes after each session for notes and follow-up |

# **10\. Claude AI Prompt Architecture**

## **10.1 Spark Brief Prompt — System Design**

The Claude API call for the Spark Brief uses a structured system prompt \+ user message pattern. The system prompt establishes the ORBIT expert persona. The user message injects the 7 form fields as structured variables.

 

| SYSTEM PROMPT — ORBIT Spark You are an expert AI business strategist trained exclusively on the ORBIT Framework (Outcome → Revenue Lever → Bottleneck → Implement → Track). You generate custom ORBIT Spark Briefs for SMB business leaders.Your writing style: McKinsey clarity meets practitioner precision. Direct, specific, zero filler. Every sentence must be commercially relevant to the leader's exact situation.Critical rules:— Never give generic AI advice— Always reference their specific industry in the lever and bottleneck sections— The Implement section must include: (1) Implementation Layer recommendation (Layer 1: Instruction / Layer 2: Automation / Layer 3: System), (2) a complete, copy-paste-ready AI prompt, and (3) one sentence on why this layer fits their situation— Metrics in the Track section must be specific numbers, not vague descriptions— Output must be valid JSON only. No preamble, no markdown fences. |
| :---- |

 

| RESPONSE SCHEMA — Spark Brief JSON {  "title": "8–10 word brief title referencing their outcome",  "readinessScore": \<integer 18–62\>,  "outcome": "2–3 sentences — restated and sharpened outcome",  "lever": "2–3 sentences — lever confirmation with industry insight",  "bottleneck": "3–4 sentences — root cause diagnosis",  "implementLayer": "Layer 1 / Layer 2 / Layer 3 — with one sentence explaining why this layer fits their situation",  "implementContext": "1–2 sentences — explains the prompt below and how to use it",  "prompt": "Full ORBIT Implement prompt — Role / Context / Bottleneck / Task / Output Format. Copy-paste ready.",  "track": "3 paragraphs — each metric named in bold, with baseline question and target",  "nextStep": "2 sentences driving to ORBIT Diagnostic booking"} |
| :---- |

 

## **10.2 Deep Diagnostic Prompt — System Design**

The Deep Diagnostic prompt is significantly larger. It includes the full scoring output from the algorithm, all 20 form responses, and instructs Claude to generate each of the 12 report sections as a structured JSON object.

 

| KEY PROMPT ENGINEERING RULES — Deep Diagnostic 1\. Pass the readiness score breakdown by category before asking Claude to narrate it — prevents hallucination2. Pass competitor names explicitly from form Q14 — Claude uses these for Section 63\. Include industry in every section prompt — specificity drives conversion4. Section 10 (Roadmap) must explicitly reference all 5 GUARD Rail letters and define each for this client5. Section 8 (Use Cases) must rank by a combination of: revenue lever alignment × effort × estimated ROI6. Request JSON only — never prose-wrapped output7. Max tokens: 4,000 for Deep Diagnostic report generation |
| :---- |

# **11\. Build Roadmap (Cursor \+ Claude Code)**

## **11.1 Build Phases**

| Phase | Name | Duration | What Gets Built |
| ----- | :---- | ----- | :---- |
| **1** | **Foundation** | Days 1–3 | Next.js project scaffolded in Cursor. Supabase project created. All env vars configured. Supabase schema created (all 6 tables \+ questions table). React Hook Form \+ Zod installed. questions table seeded with default Spark and Diagnostic questions. |
| **2** | **Spark Core** | Days 4–7 | 5-step Next.js Spark form at /assessment/spark. Step-by-step progress saving to Supabase. /api/spark/step and /api/spark/generate routes. Scoring algorithm. Claude AI API call. Results page at /results/\[sessionId\]. Lead \+ session logging. |
| **3** | **Email \+ Booking** | Days 8–10 | Resend integration — E1 email. Cal.com setup — event types, booking questions, confirmation message. Cal.com webhook → /api/booking. E2 email. |
| **4** | **Admin Dashboard** | Days 11–14 | Auth-protected /admin route. Lead pipeline view. Session feed. Analytics overview. Email log view. All reading from Supabase. |
| **5** | **Deep Diagnostic** | Days 15–21 | Custom Next.js intake form at /intake/\[token\]. Questions loaded dynamically from Supabase questions table. /api/diagnostic/submit handler. Full scoring algorithm (14-criteria). Deep Diagnostic Claude AI prompt. Report JSON generation. Admin report trigger UI. |
| **6** | **PDF \+ Report Delivery** | Days 22–25 | React-PDF report template. All 12 sections rendered. PDF stored in Supabase Storage. E4 email with PDF link. Web report view (token-based access). |
| **7** | **Polish \+ Launch** | Days 26–30 | Mobile responsiveness. Loading states. Error handling. Performance review. Vercel deployment. Domain config. Soft launch to first 10 users. |

 

## **11.2 Cursor \+ Claude Code Build Instructions**

Use these prompts in Cursor with Claude Code to build each phase:

 

| PHASE 1 PROMPT — Cursor/Claude Code Build a Next.js 14 app with App Router. Set up Supabase client using @supabase/supabase-js. Create the following tables in Supabase: leads, sessions, bookings, diagnostics, reports, admin\_events (schema provided). Configure all environment variables in .env.local: ANTHROPIC\_API\_KEY, SUPABASE\_URL, SUPABASE\_ANON\_KEY, SUPABASE\_SERVICE\_KEY, RESEND\_API\_KEY. Create a /api/spark POST route that accepts: { firstName, email, outcome, lever, bottleneck, industry, companySize }. |
| :---- |

 

| PHASE 2 PROMPT — Cursor/Claude Code In /api/spark: (1) Validate all required fields. (2) Calculate readiness score using this algorithm: \[paste scoring logic\]. (3) Call Claude API (claude-sonnet-4-20250514) with the system prompt and user message containing all form fields. (4) Parse the JSON response. (5) Store lead in Supabase leads table, store session in sessions table with brief\_json. (6) Return the brief JSON to the frontend. Create /app/results/\[sessionId\]/page.tsx that fetches the session from Supabase and renders the brief with ORBIT branding. |
| :---- |

# **12\. Risks & Mitigations**

| Risk | Likelihood | Impact | Mitigation |
| :---- | ----- | ----- | :---- |
| **Claude API returns invalid JSON breaking results page** | Medium | High | Wrap all Claude calls in try/catch. Build fallback static brief. Validate JSON schema before storing. Log malformed responses to Supabase for debugging. |
| **Duplicate form submissions** | Low | Medium | sessionId uniqueness enforced at Supabase level with unique constraint. /api/spark/generate checks for existing brief before calling Claude AI. Idempotent upsert on all step-save routes. |
| **Cal.com webhook not firing reliably** | Low | High | Add manual 'Send Intake Email' button in Admin Dashboard as backup. Log all webhook events to admin\_events table. |
| **Resend email delivery failure** | Low | Medium | All emails logged in admin\_events. Admin can resend manually from dashboard. PDF stored in Supabase Storage as permanent backup. |
| **Claude API latency on Spark brief (\>10 seconds)** | Medium | Medium | Show animated loading screen with progress steps. Implement streaming response if latency becomes user-experience issue. |
| **Low Spark-to-booking conversion (\<3%)** | Medium | High | A/B test teaser section copy. Add social proof (testimonials) to results page. Add exit-intent popup with softer CTA (email course vs booking). |
| **Form drop-off mid-assessment** | Medium | Medium | Progress bar shown on all steps. Each step auto-saves to Supabase — partial leads recoverable from admin dashboard. Email captured at Step 5 before generation. Session resume link sent if email captured and brief not yet generated. |

# **13\. Admin Question Manager**

| Why This Module Exists All assessment questions — both Spark and Deep Diagnostic — are stored in Supabase and rendered by Next.js. There is no third-party form tool. The Question Manager gives you full control: edit question text, add new questions, reorder, toggle active/inactive, adjust scoring weights, and preview the live form — all from inside your admin dashboard. Changes go live immediately with no deployment required. |
| :---- |

 

## **13.1 Architecture Decision**

| Form | Form Engine | Reason |
| :---- | ----- | :---- |
| **Spark Form (5 steps)** | **Next.js (hardcoded steps)** | 5 fixed steps, rarely changes. Steps are React components. Question text editable via Question Manager but step structure is fixed. |
| **Deep Diagnostic (20 questions)** | **Next.js (dynamic from Supabase)** | All questions loaded from Supabase questions table at render time. Full Question Manager control — add, edit, reorder, version. |

 

## **13.2 Supabase Table — questions**

| Column | Type | Description |
| :---- | :---- | :---- |
| **id** | *UUID (PK)* | Auto-generated unique identifier |
| **form\_type** | *TEXT* | 'spark' or 'diagnostic' |
| **block** | *TEXT* | Block letter: A through E (diagnostic), 'main' (spark) |
| **block\_label** | *TEXT* | Human-readable block name, e.g. 'AI Readiness' |
| **question\_number** | *INTEGER* | Display order within the block |
| **global\_order** | *INTEGER* | Global sort order across all questions |
| **question\_text** | *TEXT* | The question as shown to the user. Required. |
| **helper\_text** | *TEXT* | Subtext shown below the question. Optional. |
| **example\_text** | *TEXT* | Example answer shown in a callout box. Optional. |
| **input\_type** | *TEXT* | 'text' | 'textarea' | 'select' | 'radio' | 'scale' | 'multiselect' |
| **options\_json** | *JSONB* | Array of option objects: \[{label, value, score}\] |
| **is\_required** | *BOOLEAN* | If true, form cannot advance without answering |
| **is\_active** | *BOOLEAN* | If false, question is hidden from form but not deleted |
| **scoring\_category** | *TEXT* | Which readiness category scores this: A/B/C/D/E |
| **scoring\_weight** | *INTEGER* | Points this question contributes to its category (1–5) |
| **orbit\_step** | *TEXT* | Which ORBIT step this answer informs: O/R/B/I/T |
| **version** | *INTEGER* | Increments on every edit — enables version history |
| **updated\_at** | *TIMESTAMPTZ* | Auto-updated on every edit |
| **updated\_by** | *TEXT* | Admin email of last editor |

 

## **13.3 Admin UI — Question Library (Main View)**

URL: /admin/questions — Shows all questions grouped by form type and block. Entry point for all question management.

 

| UI Element | Behaviour |
| :---- | :---- |
| **Form Type Tabs** | Two tabs: 'Spark Form (5Q)' and 'Deep Diagnostic (20Q)'. Active tab filters the list. |
| **Block Accordion** | Questions grouped into collapsible blocks (A–E). Header shows: block letter, name, question count, and 'Add Question' button. |
| **Question Row** | Shows: question number, first 80 chars of text, input type badge, active toggle, scoring weight, and three icons: Edit / Reorder / Delete. |
| **Active Toggle** | Inline on/off. Toggling OFF hides the question from the form instantly. Warning shown if disabling a required question. |
| **Drag Handle** | Drag icon on left of each row. Reorder within a block. On drop, global\_order and question\_number update in Supabase. |
| **Add Question** | One per block \+ one global button. Opens Question Editor drawer. |
| **Search Bar** | Filters by keyword in question\_text or helper\_text in real time. |
| **Preview Form Button** | Opens a modal showing the form exactly as a user would see it — read-only. |
| **Version History** | Link on each row. Opens a slide-out showing all past edits with timestamps and editor name. |

 

## **13.4 Admin UI — Question Editor Drawer**

Right-side slide-out drawer. Opens on Add or Edit. No page navigation required.

 

| Field | Input Type | Rules |
| :---- | :---- | :---- |
| **Form Type** | *Dropdown (locked on edit)* | 'Spark' or 'Diagnostic'. Cannot change after creation. |
| **Block** | *Dropdown* | A–E for diagnostic. Auto-populates scoring\_category. |
| **Question Text** | *Textarea* | Required. Max 300 chars. Character counter shown. |
| **Helper Text** | *Textarea* | Optional. Max 200 chars. Shown below the question. |
| **Example Text** | *Textarea* | Optional. Shown in a gold callout box as a sample answer. |
| **Input Type** | *Dropdown* | text | textarea | select | radio | scale (1–5) | multiselect. Changing type clears options. |
| **Options** | *Dynamic list* | For select/radio/multiselect: add/remove/reorder options. Each has label, value, and optional score override. |
| **Required** | *Toggle* | If Yes, user cannot advance without answering. |
| **Active** | *Toggle* | If No, question hidden from form. Warning if scoring question is deactivated. |
| **Scoring Weight** | *Number (1–5)* | Points this question contributes to category total. Default 5\. |
| **ORBIT Step** | *Dropdown* | O / R / B / I / T. Tags which prompt section this answer feeds. |
| **Save** | *Primary button* | Saves to Supabase, increments version, writes to question\_versions, refreshes list. |
| **Save & Preview** | *Secondary button* | Saves then opens Preview modal focused on this question. |
| **Cancel** | *Tertiary button* | Closes drawer. Confirm discard if unsaved changes exist. |

 

## **13.5 Form Preview Modal**

Full read-only rendering of the form as a user would see it. Accessible from any question row or the main 'Preview Form' button. Reads live from Supabase — shows exact current state. Inactive questions hidden. Scoring weights shown as admin-only badges. Input types render correctly (text boxes, scale sliders, dropdowns, radio cards).

 

## **13.6 Version History**

Every question edit creates a row in the question\_versions table. The Version History slide-out shows a timeline of all changes: version number, date/time, editor email, and an auto-generated change summary (e.g. 'Question text changed', 'Option added: Expand', 'Scoring weight: 3 → 5'). One-click Restore creates a new version record from any historical state — history is never overwritten.

 

## **13.7 Scoring Logic When Questions Change**

| Rule | How It Works |
| :---- | :---- |
| **Category max recalculates automatically** | When scoring\_weight changes or a question is added/disabled, category max \= SUM of scoring\_weight for all active questions in that category. |
| **Scores are percentage-normalized** | AI Readiness Score displayed as X / current\_max. Tier boundaries are stored as percentages in a scoring\_config table, so they remain valid regardless of question count. |
| **Legacy sessions unaffected** | Sessions completed before a question edit retain their original score. Scores are stored as raw JSON in Supabase, not recalculated on read. |
| **Admin warning on weight changes** | Yellow warning banner in the editor: 'This will affect all future readiness scores. Past sessions are not affected.' |

 

## **13.8 How Question Edits Flow into Claude AI Prompts**

| Dynamic Prompt Assembly 1\. User submits Deep Diagnostic form2. /api/diagnostic receives all answers as { questionId: answer } pairs3. API fetches all active questions from Supabase, including question\_text and orbit\_step4. Answers are mapped to questions by ID, then grouped by orbit\_step5. Claude AI prompt is assembled with each ORBIT step section populated from live question data6. If you edit a question's text in the Question Manager, the next AI report automatically uses the new text — no code change needed7. If you add a new question tagged orbit\_step \= 'B', it automatically appears in every future report's bottleneck section |
| :---- |

 

## **13.9 Additional Tables Required**

| Table | Key Columns |
| :---- | :---- |
| **question\_versions** | id, question\_id (FK), version, question\_text, helper\_text, example\_text, input\_type, options\_json, scoring\_weight, is\_active, changed\_by, changed\_at, change\_summary |
| **scoring\_config** | id, category (A–E), category\_label, tier\_name, min\_pct, max\_pct, tier\_description, updated\_at |

 

## **13.10 Cursor / Claude Code Build Prompts**

| PROMPT — Question Manager Backend (API Routes) Create the following Next.js API routes in /app/api/admin/questions/:GET route.ts — fetch all questions grouped by form\_type and block, ordered by global\_orderPOST route.ts — create new question, auto-set global\_order to end of block, version \= 1PUT \[id\]/route.ts — update question, increment version, write to question\_versions tableDELETE \[id\]/route.ts — soft delete only: set is\_active \= false, never hard deletePUT \[id\]/reorder/route.ts — accepts { newPosition, blockId }, recalculate global\_order for all questions in blockGET \[id\]/versions/route.ts — return all rows from question\_versions where question\_id \= idPOST \[id\]/restore/\[version\]/route.ts — copy version row back to questions table, increment versionAll routes require Supabase Auth session check. Return 401 if not authenticated. |
| :---- |

 

| PROMPT — Question Manager Frontend Create /app/admin/questions/page.tsx with:1. Tabs for 'Spark Form' and 'Deep Diagnostic'2. Block accordion sections (A–E) using Radix UI Accordion3. Question rows with drag handle (react-beautiful-dnd), text preview, input type badge, active toggle, edit and delete icons4. Question Editor as Radix UI Sheet (right slide-out). All fields from Section 13.4. On save: POST or PUT, refresh list, close drawer.5. Preview modal as Radix UI Dialog. Render active questions as read-only form with correct input types.6. Version history as Radix UI Sheet. Timeline view with Restore button.7. Supabase Realtime subscription on questions table — auto-refresh if questions edited in another browser tab. |
| :---- |

# **14\. Success Metrics & 90-Day Targets**

| ORBIT-Aligned Outcome Statement O — Launch a working ORBIT App that delivers 500 completed Spark sessions in 90 days, capturing 500 qualified email leads and converting 5% (25 leads) into ORBIT Diagnostic bookings.R — ACQUIRE. Every completed session is a qualified lead entering the OrbitumAI consulting funnel.B — The bottleneck is time-to-proof. Prospects read about ORBIT but never experience it. The app closes this gap.T — Review every Friday: sessions started, sessions completed, emails captured, booking CTA clicks, bookings confirmed. |
| :---- |

 

| Metric | Week 2 Target | Week 6 Target | Week 12 Target |
| :---- | ----- | ----- | ----- |
| **Sessions started per week** | 10 | **35** | **60+** |
| **Sessions completed per week** | 7 (70%) | **25 (70%)** | **42 (70%)** |
| **Email captures per week** | 7 | **25** | **42** |
| **Booking CTA clicks per week** | 1 | **5** | **8** |
| **ORBIT Diagnostic bookings per week** | 0–1 | **1–2** | **3+** |
| **Cumulative bookings (90 days)** | — | **—** | **25+** |
| **Admin dashboard active use** | Daily check | **Daily check** | **Daily check** |

   
 

| The ORBIT Promise You are not building another AI tool. You are building the proof that ORBIT works — for every business leader who has ever known AI matters but never known exactly what to do next Monday morning. *Strategy First. Implement Second. Results Always.* |
| :---: |

