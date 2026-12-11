# Hackathon playbook

A repeatable plan for a 3 to 5 week hackathon, built from the SkillForge retro (Agentic AI University Hackathon 2026) and the Mindster retro (GDGoC ITB STACK 2026, out at semifinal with 71.3/100). Use it at kickoff, then at each checkpoint. For multi-round competitions (abstract, then proposal plus video, then a final day), also follow section 0c.

**Hard gate: do not brainstorm, list or score ideas until sections 0 and 0a are done and saved as notes (sponsor research + common problems per track, with links).** If you hand idea work to another agent, thread or subagent, paste this gate and the 0a checklist into its brief, because it won't load this skill by itself. Every idea must map to a named common problem and say how it uses the sponsor stack. The bar for an idea: a feasible solution to a real human problem where AI is essential, not a bolt-on.

## 0. Kickoff (day 1)

Collect and write down, in one project note:
- The theme in one word (e.g. "agentic") and what "full marks" means for it. If there is no rubric, ask the committee or a mentor directly.
- Sponsors and their stacks (e.g. SAP AI Core, AWS). Pick the sponsor stack on day 1 for models and hosting. Switching late cost a week of fixes.
- Finals rules: time per team, mandatory template, disclosure rules, what to bring.
- How judges will test the app: do the research step in section 4a on day 1 and save the quotes in the note.
- The sponsor's own problem slides (e.g. a "six pillars" slide). Pick ONE pillar to go deep on, not all.
- Start a decision log (the journal table from the hackathon-retro skill). One line per decision, as it happens.

## 0a. Common problems in the track (before choosing an idea)

In 2026 our idea matched what the sponsor said it wanted only by luck, on the day of their presentation. Don't rely on luck: find out what the track's case owners are looking for before picking an idea.

- Research every sponsor and case owner, and save links with one line each in a "sponsor research" note:
    - Their company and tech blogs, engineering blogs, newsroom and press releases.
    - Case studies, whitepapers, annual and sustainability reports, investor presentations.
    - Talks, webinars and conference videos (YouTube), and podcasts with their leaders.
    - LinkedIn posts by their tech, digital, AI and plant leaders, and their job posts (they show which systems and skills they are hiring for).
    - The cloud and AI partners' blogs about them (e.g. SAP, AWS customer stories) and past hackathon winners or case briefs from the same sponsor.
    - Kickoff and briefing slides, case documents, and committee Q&A. Ask the committee for sponsor slides from briefings or past years.
- Write a "common problems" list for the track: 5 to 10 problems the case owners repeat, each with who feels it, the data it needs, and a cited number if one exists.
- Map each candidate idea onto that list and onto the sponsor's framework (pillars, layers, process steps). Prefer going deep on one pillar and touching the next ones over covering all of them thinly.
- Sponsor slides often show the solution they already have in mind, sometimes with a mock screen. Treat each detailed slide as a spec: copy its inputs, outputs and impact words into the PRD, build the parts that fit your idea, and name the gaps on the roadmap slide.
- Re-check on the sponsor's presentation day and use their words in the pitch.

### Example: Intelligent Manufacturing track (APP Group, Agentic AI Hackathon 2026)

From three sponsor slides shown on stage.

**Slide 1: "Intelligent Manufacturing". A predictive, connected and AI-driven manufacturing operation to optimize productivity, quality and reliability.**

Six pillars:
1. Intelligent production planning: demand forecasting, production planning and scheduling, capacity optimization.
2. Smart production and process optimization: pulping and stock preparation, paper machine and converting, real-time process optimization.
3. Predictive maintenance and asset reliability: equipment monitoring, predictive maintenance, downtime prevention.
4. Intelligent quality management: quality prediction and defect detection, automated inspection, root cause analysis.
5. Smart energy and sustainability: energy optimization, water and chemical consumption, waste reduction and emission monitoring.
6. Intelligent material and inventory management: raw material planning, material consumption and WIP tracking, inventory optimization.

End-to-end flow: 01 plan and schedule, 02 material preparation, 03 production process, 04 quality control, 05 finishing and converting, 06 warehouse and handover.

AI and Manufacturing Intelligence Layer (predict, optimize, recommend) over MES, ERP/SAP, data platform, AI/ML and AI agents.

**Slide 2: "Building the Data Foundation for Intelligent Manufacturing". Turning real-time plant signals into trusted, contextualized and AI-ready data.**

1. Data sources: production equipment and sensors (paper machine, DCS/PLC, quality sensors); operational systems (production orders, quality records, maintenance/CMMS); enterprise context (product grades, material specs, production targets); other sources (lab systems, energy and utilities, external data).
2. Operational data platform: an industrial data platform with real-time data collection, historian and storage, monitoring and visualization.
3. Manufacturing data foundation: data ingestion and integration (connect plant and enterprise data); data quality and validation (accurate, consistent signals); contextualization and data modeling (link tags to machines, lines and products); unified historian and governance (time-series data with metadata and access control). Supported by metadata, master data, data catalog, governance and access control.
4. AI-ready data products (trusted AI-ready data): machine and process data (clean, structured, ready for analytics); production and quality data (trusted, with business meaning); asset and material context (integrated across equipment, materials and products).
5. Consumption and business impact (advanced analytics): prediction, anomaly detection, AI agents and decision support; outcomes such as reduce sheet breaks, improve quality and optimize production.

**Slide 3: "Production Scheduling" (pillar 01 in detail). AI-powered production planning that considers demand, machine health, sheet breaks and real-time constraints to put the right product on the right machine.**

- Inputs: demand forecast and orders; machine and sensor data (health, speed, vibration, temperature, sheet break events); constraints (capacity, grade changeovers, maintenance, operating rules); raw material, WIP and finished goods stock; quality specs and customer requirements; shifts, labour, utilities, logistics and shipment plan.
- Engine: a multi-objective AI scheduler with real-time constraints that re-schedules when demand or machine condition changes.
- Outputs: an optimized production schedule, right machine and grade allocation, a changeover plan and maintenance recommendations.
- Context it uses: machine health (pick the best machine per grade), sheet break prediction (a sheet break is when the paper tears on the machine, stopping the line and wasting paper), and anomaly detection (early warnings, deviation analysis, auto-adjusted schedule).
- Screen: a weekly Gantt chart, one row per paper machine (PM01 to PM05), one coloured bar per tissue grade.
- Impact: higher machine utilization, fewer sheet breaks, better schedule adherence, higher output.
- Where SkillForge fit: our alarm -> CP-SAT reroute is this loop for one shift. Missing: sheet break prediction, grade changeover planning, a week-long horizon.

**Common problems this implies:** unplanned downtime and slow recovery; sheet breaks; plant data scattered across PLC, MES, CMMS and SAP and not trusted; signals not linked to machine, line or product context; quality defects found late; energy, water and chemical waste; schedules that can't react to disruptions or machine health. SkillForge was strong on pillar 3 feeding pillar 1 (exactly what slide 3 shows), partly on 6, and it used the data foundation's sources (PLC, CMMS cases, SAP orders).

## 0c. Multi-round competitions (abstract, proposal, final day)

Learned from Mindster (STACK 2026): we scored a flat 3.5/5 on every criterion and missed the Top 10. The product was about 70% built, but the judges never saw proof that it worked.

- **Each round's rubric decides that round. Don't save work for a later round you might not reach.** We read the final rule "retain meaningful development work for Final Day" as a reason to hold back, while the semifinal was scoring testing and progress. Build and test the core loop before the semifinal deadline. Keep only 2 to 3 add-ons for the final day.
- **If a rule seems to conflict with winning the current round, email the committee** and save their answer in the kickoff note.
- **Lock the idea after round 1.** Use the judges' round 1 comments to narrow it, not to switch it. We renamed and re-scoped three times (Rootcause, Coursebase, Mindster), and it cost us testing time.
- **Validation must come from real target users on the real product.** An opinion survey (n=10, wrong year group) and a pilot with AI-written, AI-graded questions both counted as weak. Aim for 5 to 10 people from the exact target group, using their own work, with an expert (TA or lecturer) marking the answers. If people volunteer to test, run that session within a week.
- **Read your own data for warnings.** If the evidence points against the core claim (5 of 9 blamed "careless" mistakes, not a missing concept), design and test a feature that handles it, and show the result.
- **Benchmark the core technical claim against a simple baseline** (e.g. GraphRAG vs plain RAG vs ChatGPT on the same questions) in one table.
- **Show everything already built.** Mindster's code already split a "concept" mistake from a "slip", the exact thing the judges asked for, but neither the proposal nor the video showed it. Before submitting, list every working feature and check that each one appears in the doc or video.
- **Clearly label hand-made parts** (e.g. a hand-written course map, a single scripted demo problem), and plan when the real version will replace them.

## 0b. Idea package (always, before building)

Make these four, in this order, and keep each as one living doc or page that gets edited, not replaced:

1. **Scoring rubric on the idea.** Score the idea (and any rival ideas) against the judging criteria: the official rubric if there is one, otherwise theme fit, fit with the track's common problems (0a), innovation, technical depth, sponsor stack use, impact with a baseline, feasibility in the time left, and demo-ability. Give each criterion a weight, a 1 to 5 score and one line of evidence. Pick or sharpen the idea from the scores, and re-score after mentor feedback.
2. **PRD (product requirements doc).** Problem with cited numbers, target user and persona, the one core loop, must-have vs nice-to-have features, what is out of scope, success metrics, and the demo scenario.
3. **TDD (technical design doc).** Architecture and components, data flow, model path and sponsor services, APIs and data model, fallbacks when the model or a service is down, what is simulated or mocked, risks, and the test plan.
4. **System proposal and HTML prototype.** A short system proposal (the pitch-ready version of the PRD and TDD: problem, solution, architecture diagram, impact, roadmap) plus a clickable single-file HTML prototype of the core loop screen. Show both to the mentor before writing real code.

## 1. Week 1: the core loop on screen

- Build the theme's core loop end to end, even if crude. For an agentic theme: trigger -> plan -> tool calls -> one human sign-off -> result, visible as one run with a trace.
- Reuse existing parts and add a fixed fallback so the demo never stalls when the model is down.
- Ship a public link (cheapest host on sponsor credits) and a one-command redeploy.
- Add a smoke test that runs after every deploy against the live URL: a 1 to 2 minute check that the core path works at all (e.g. upload the sample, see the result, ask one question and get a cited answer). If it fails, the deploy is broken before anyone else sees it. Passing unit tests do not prove the deployed site works.
- A branch is done only when its PR is merged to main. Check for forgotten unmerged branches at every checkpoint.
- Test on a production-like setup (real storage, database, realistic file sizes), not just one dev server.

## 2. Week 2: mentor and testers

- Email the mentor with a link and ask: "What earns full marks? What is missing?" Send a second update with the fixes and ask for a rubric-by-rubric review.
- Get 3 to 5 outside testers on a form with pass/partial/fail per step. Include a phone and an iPhone.
- Talk to at least one real customer (interview or letter of interest). Simulated personas are not evidence.
- Run one real-user test whose result you can put in a table: real inputs, expert grading, and a measured outcome (e.g. diagnosis matches the TA in X of Y cases, then the student solves a new problem without hints).

## 3. Week 3: pitch

- Problem slides use only cited numbers from sources you opened. Demo numbers are labelled "modelled", never "saved".
- One memorable innovation line, one baseline (e.g. downtime h/month or MTTR), one persona.
- Name the strongest competitor first and say what you do that they don't, using "in their public docs".
- Framing for agentic themes: "acts on its own, asks only before irreversible writes" (supervised autonomy). Never "needs a human" or "assists".
- Architecture slide names the model path and the sponsor services.
- Write a judge Q&A doc with honest limits before anyone asks.
- Close the loop past approval: show proof the fix worked (recovery verified, case logged, know-how saved).

## 4. Freeze (3 days before finals)

- Run the QA test template before each demo or deadline, and fix anything it flags before you say the site is ready.

- No new features. Only demo bugs, rehearsal and backup video.
- Fix one demo scenario and one clock time; regenerate every slide number and screenshot from the live app after the last code change.
- Rehearse on a phone hotspot, from a fresh state, at the venue's hour. Check IP allowlists and API keys work from a new network.
- Prepare a disclosure slide: what changed since submission, what is simulated or mocked.

## 4a. How judges test the app (online hackathons, e.g. Devpost)

**Research step (day 1, and again in freeze week).** Read the sources yourself (fetch or scrape the pages; never answer from memory) and save exact quotes with links in the kickoff note:
- The official rules page (e.g. `<event>.devpost.com/rules`): sections on Testing, Submission Requirements, Judging Criteria, Judging Period dates, availability "until the Judging Period ends", and changes after the deadline.
- The event's overview, FAQ, updates and discussion tabs, and any judging or "how to submit" blog post by the organiser or sponsor (e.g. the sponsor's blog, Devpost's blog and help center articles on judging and on testing instructions).
- Past editions: the winners gallery and any judge interviews or recap posts, to see whether judges clicked through apps or scored mostly from videos.
- Ask the organiser in the discussion tab or by email if the rules don't say whether judges test, which device or browser they use, or how long the app must stay up.
Write the answers to: Do judges have to test? Can they score from video only? Is AI-driven judging used? How long must the app stay live? Where do test credentials go? What may change after the deadline?

**What we learned at Kiroween 2026** (Devpost rules, checked 4 Dec 2026; re-check, wording differs per event):
- **Testing is optional for judges.** "Judges are not required to test the Project" and "may choose to judge based solely on the text description, images, and video." Judging "may utilize expert panels, peer review, automated AI-driven analysis, or any combination." So the video and description carry most of the score: they must show the full core loop working.
- **No stress testing.** Plan for a judge who opens the URL, clicks the sample, looks at the main result screens, asks one question, and maybe uploads one small file. Nobody uploads a 1 GB file. Don't spend the last day on scale; spend it on the sample path never failing.
- **Availability is the real risk.** The project must stay free and unrestricted "until the Judging Period ends" (Kiroween: about 2 months after the deadline), and "failure to provide access ... when requested may result in disqualification." Use an always-on host with persistent storage (data must survive restarts and redeploys), isolate heavy jobs so one bad upload can't take the server down, and keep the sample data built into the image or re-seeded on start. A laptop plus tunnel is not acceptable.
- **Must match the video.** The project "must function as depicted in the video and/or expressed in the text description." Freeze the live app to what was filmed; don't swap in untested changes after filming.
- **Give judges a path.** Put test credentials and 3 to 5 click-by-click testing steps (sample first) in the private testing field of the submission form.
- **No changes after the deadline.** "Once the Submission Period has ended, you may not make any changes or alterations to your Submission." Anything you want scored must be in the repo, video and form before the deadline; roadmap items go in a clearly separate roadmap.
- **Schedule checks.** Run the live smoke test daily until the judging period ends (a scheduled task works), and fix outages within a day.

## 5. After the event

- Run the hackathon-retro skill within a week while memory is fresh: placing, judge comments, what worked, what didn't.
- Update this playbook with any new lesson (edit, don't add a new file).
