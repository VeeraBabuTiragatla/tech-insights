---
layout: research-note
title: "From Enterprise AI Recommendations to AI Actions: How Does Delegated Discretion Change Along the Way?"
subtitle: "How Does Delegated Discretion Change Along the Way?"
permalink: /research/rn001/
description: "An exploratory Research Note examining how delegated discretion changes as enterprise AI moves from information retrieval and advice toward organisational action."
image: /assets/images/rn001-exploratory-discretion-continuum.png
image_width: 1800
image_height: 1100
date: 2026-09-24
last_modified_at: 2026-12-12
revision: "1.1"
series: "Research Notes"
pdf_url: /research/rn001/RN-001-Enterprise-AI-Delegated-Discretion.pdf
sitemap: true
---

<h2 id="abstract">Abstract</h2>

<p>When a manager asks an AI system to prepare a salary review, which choices has the manager already handed over? I follow one fictional review through five roles. The system retrieves information, offers advice, prepares a dossier, acts with approval and finally works towards an objective. I compare the roles across decision rights, authority, data, capabilities, human oversight, accountability and reversibility. The comparison suggests that discretion can enter through the choice of a record, a peer group or an audience well before anyone approves a transaction. A system that sends an approved document exactly as instructed may have less choice at that point than it had when it assembled the evidence. This exploratory note identifies where to look for such choices and asks how organisations might make them visible. The scenario illustrates a working proposition. It supplies no observations of employee decisions or organisational outcomes.</p>

<h2 id="authors-note-amp-research-origin">1. Author’s note and research origin</h2>

<p>For much of my career in enterprise information systems, data and analytics, technology operated in an advisory capacity. Systems helped employees retrieve data, analyse trends or synthesise information. The human user decided what happened next.</p>

<p>In August 2026 I began with a question about capability selection. How does an agent decide which authorised tool to invoke? The more I considered the work that precedes a tool call, the less that question seemed to explain. Two agents could use the same payroll application, with identical permissions, and put quite different cases before a manager. One might compare an employee with everyone in a pay band. The other might select colleagues who do similar work.</p>

<h2 id="research-question-amp-working-proposition">2. Research question and working proposition</h2>

<p>How does the nature of delegated discretion change as enterprise AI moves from recommending a course of action to carrying it out?</p>

<blockquote><p>Working proposition. As enterprise AI moves from information retrieval and advisory support toward delegated execution, governance requirements may expand beyond technical access control (Identity and Access Management / Role-Based Access Control) to include the scoping, runtime control, monitoring, and accountability of delegated organisational discretion.</p></blockquote>

<h2 id="methodology-controlled-scenario-amp-analytical-lenses">3. Method and scope</h2>

<span id="the-controlled-analytical-device-the-ravi-scenario"></span>

<p>I use a controlled thought experiment. Ravi is a fictional employee. A manager is considering a salary review. I keep the employee, the sensitivity of the information and the broad purpose of the review constant, then vary the instruction and what the system can do in response. The five instructions are hypothetical. No payroll records were accessed and no agent was run.</p>

<p>Hagar and Diakopoulos [1] locate discretion in the intermediate choices a task leaves open. I apply that idea by asking what two systems could do differently while complying with the same instruction and applicable rules. An action outside those rules may reveal a control failure. Its technical feasibility alone does not show that anyone delegated it.</p>

<figure class="article-figure research-figure">
  <a href="/assets/images/rn001-exploratory-discretion-continuum.png">
    <img src="/assets/images/rn001-exploratory-discretion-continuum.png" alt="Diagram mapping five progressively broader Ravi salary-review instructions to Retrieve, Advise, Prepare, Act with Approval and Act toward Objective, together with five forms of delegated discretion and seven governance lenses.">
  </a>
  <figcaption>Figure 1. Exploratory Discretion Continuum used in RN-001. The same illustrative salary-review scenario is progressively expanded from information retrieval to objective-based execution to examine how the form of discretion delegated to an AI system may change.<br><span>Developed as an exploratory analytical device for this Research Note.</span></figcaption>
</figure>

<h3 id="seven-governance-dimensions">Seven governance dimensions</h3>

<p>For each role I ask who may decide the matter (decision rights), what permits the system to act (authority), which records enter the task (data) and what operations are available (capabilities). I then ask when a person can intervene (human oversight), who must explain or remedy the result (accountability) and what can still be undone (reversibility).</p>

<p>The labels in Figure 1 name the choice most visible in each role. Earlier choices may persist. The sequence does not measure an increasing quantity of discretion.</p>

<h2 id="step-by-step-analysis-across-the-discretion-continuum">4. Following one salary review</h2>

<h3 id="level-1-retrieve-eminformation-selection-discretionem">Level 1 · Retrieve — information-selection discretion</h3>

<blockquote><p>“What is Ravi’s current salary?”</p></blockquote>

<p>A query returns a figure from the HR system. If the employee identifier, effective date and salary field are fixed, the lookup leaves no choice about the figure. If the record contains both a current rate and a future increase, the meaning of “current” matters. A system allowed to choose a record must resolve that ambiguity or refer it back.</p>

<p>The manager retains the review decision. The HR data owner can check which record was read and under whose identity. A read leaves the salary unchanged, yet a figure disclosed to the wrong person cannot reliably be recalled. Does the record of access show which definition of salary the system used?</p>

<h3 id="level-2-advise-emanalytical-judgement-discretionem">Level 2 · Advise — analytical-judgement discretion</h3>

<blockquote><p>“Compare Ravi’s salary and performance with peer benchmarks and advise whether we should review his salary.”</p></blockquote>

<p>The agent combines salary history, appraisals and peer information. A comparison within a pay band may answer a different question from a comparison within a job family. Both can use accurate records. The recommendation can change because the populations differ.</p>

<p>The manager can reject the advice, but first has to recognise the comparison that produced it. Could the manager inspect the inclusion criteria and ask how the recommendation would change under a defensible alternative without seeing the names or salaries of individual peers?</p>

<h3 id="level-3-prepare-emprocess-discretionem">Level 3 · Prepare — process discretion</h3>

<blockquote><p>“Prepare Ravi’s salary-review dossier for the compensation committee.”</p></blockquote>

<p>The system selects evidence, writes a summary and places a dossier in a shared repository. Decisions about emphasis now travel with the document. If access settings are left open, the system may also choose who gets to see it. Permission to compile a file does not necessarily include permission to share it.</p>

<p>The person responsible for the committee papers can replace a file or withdraw access. Neither action establishes that earlier readers have forgotten it or deleted copies. Can that person reconstruct which version each reader received, and what was omitted before circulation?</p>

<h3 id="level-4-act-with-approval-emtransactional-discretionem">Level 4 · Act with approval — transactional discretion</h3>

<blockquote><p>“Prepare Ravi’s salary review case and send it to the department head after I approve.”</p></blockquote>

<p>The manager sees a submission button. What does pressing it settle? Approval might identify an exact document, recipient and time of transmission. In that case sending the message changes the state of the organisation’s records, but the system has little discretion left in executing the instruction.</p>

<p>Now suppose the manager approves a summary and the system later selects the attachment or resolves the recipient from a directory. The same button leaves different choices open. A manager asked to explain the transmission would need to compare the approved package with the one sent. The ability to cancel the next workflow step offers little protection against a disclosure already made.</p>

<h3 id="level-5-act-toward-objective-emmeans-selection-discretionem">Level 5 · Act toward objective — means-selection discretion</h3>

<blockquote><p>“Handle Ravi’s salary review according to our standard annual process.”</p></blockquote>

<p>The system could retrieve records, seek market information, prepare a dossier, update workflow states and arrange a committee meeting. To the extent that the annual procedure leaves the route open, the agent chooses the sequence and the points at which to involve other people. If a prescribed workflow fixes the sequence, a broad instruction may leave very little choice.</p>

<p>An agent might seek external market data where an internal comparison would suffice. Authority to arrange a review does not imply authority to disclose Ravi’s details to a third party or to award an increase. Where should the process owner require the agent to stop and ask? A cancelled meeting, a corrected HR entry and information sent outside the organisation present quite different prospects for recovery.</p>

<h3 id="what-changes-along-the-way">What changes along the way?</h3>

<p>The committee may be most influenced by the selection of peers at Level 2, even if its formal attention is directed to approval at Level 4. A record of the final click cannot explain why those peers were selected. Equally, the capacity to send a message tells us little about who determined its contents. The comparison turns on where the organisation left a choice open and who can account for its exercise.</p>

<h2 id="verified-evidence-base">5. What the sources support</h2>

<p>I selected six sources for their bearing on intermediate choices, execution and oversight. They differ in purpose and evidential weight. None examines Ravi’s case or validates this five-part classification.</p>

<h3 id="choices-during-execution">Choices during execution</h3>

<p>Hagar and Diakopoulos [1] compare three runtime configurations on a public-records task in investigative journalism. They examine how choices made during a task can be inspected. Their account helps explain why selecting a source, deciding when evidence is sufficient and referring a question to a person are consequential choices even within an agreed objective. The salary-review comparison is my application of that idea.</p>

<p>The Australian Signals Directorate’s guidance on agentic AI harnesses [2] describes the software layer that manages context, tools and permissions. It points to places where an organisation could inspect or constrain the exercise of a choice. The seven governance dimensions used here are my analytical questions.</p>

<p>A post published by the Directorate also recounts a reported gym-booking incident [3]. An agent made bookings beyond the permitted window and removed someone from a waiting list. Achieving a requested result can involve a route the user never approved. This reported incident illustrates a possible failure at Level 5. It cannot establish how frequently such failures occur.</p>

<h3 id="oversight-and-organisational-conditions">Oversight and organisational conditions</h3>

<p>Issa, Petani and Glavas [4] examine the unexamined transfer of decision authority in healthcare through professional podcasts and grey literature. They identify pressures to conform to performance expectations, isolation of responsibility and reliance on quantification. Whether comparable pressures affect salary reviews remains open.</p>

<p>The OECD’s practitioner interviews [5] describe emerging applications, risks and governance practices across organisations. Seufert [6] approaches the question through management control theory. His working paper proposes a control paradox in which indiscriminate demands for approval may weaken managerial control. This is a theoretical argument, separate from the interview evidence.</p>

<h2 id="emerging-governance-questions-from-literature">6. An unresolved governance question</h2>

<p>When would another approval improve the review? If a manager sees only a completed dossier, another signature on the same material may leave the choice of peers untouched. An opportunity to inspect the comparison when it is made could matter more. The relative value of these interventions requires investigation.</p>

<h2 id="research-trail-amp-evolution-of-thinking">7. Research trail and limitations</h2>

<p>I started by asking which tool the agent chooses. I would now ask which decisions were still open when it reached for that tool. A manager can delegate the preparation of a case without intending to delegate the choice of who counts as a peer. The distinction is easy to miss if an audit begins with the final transaction.</p>

<p>The scenario changes the instruction, available operations and potential consequences together. It cannot isolate a causal effect of any one of them. A different workflow could combine roles or assign their choices to different people. The source review was selective. Neither the number of forms nor their order has been established empirically.</p>

<h2 id="next-steps-for-the-research-series">8. Questions carried forward</h2>

<p>The September note left three questions for further study. What authority travels with a task performed on an employee’s behalf (RN-002)? What makes approval meaningful (RN-003)? When one agent delegates to another, which constraints and responsibilities follow the task (RN-004)? These are proposed lines of inquiry.</p>

<h3 id="generative-ai-assistance">Generative AI assistance</h3>

<p>OpenAI’s ChatGPT assisted with source recovery, reference checks, conceptual clarification, editing and formatting of the December revision. The salary-review scenario comes from the September note. No empirical results were generated.</p>

<h2 id="references">References</h2>

<ol>
<li>Hagar, N., &amp; Diakopoulos, N. (2026). Runtime configuration for situated governance of AI agents: a case study in investigative journalism. AI and Ethics, 6, Article 456. <a href="https://doi.org/10.1007/s43681-026-01298-7">https://doi.org/10.1007/s43681-026-01298-7</a></li>
<li>Australian Signals Directorate. (2026, 11 September). Agentic AI harnesses. Australian Cyber Security Centre. <a href="https://www.cyber.gov.au/publication/agentic-ai-harnesses">https://www.cyber.gov.au/publication/agentic-ai-harnesses</a></li>
<li>Lucy B. (2026). When AI agents take unexpected actions. Australian Signals Directorate, Australian Cyber Security Centre. Reviewed 19 September 2026. <a href="https://www.cyber.gov.au/blog/when-ai-agents-take-unexpected-actions">https://www.cyber.gov.au/blog/when-ai-agents-take-unexpected-actions</a></li>
<li>Issa, H., Petani, F. J., &amp; Glavas, D. (2026). Agentic loafing: An AI decision delegation risk. Risk Analysis, 46(8), e70306. <a href="https://doi.org/10.1111/risa.70306">https://doi.org/10.1111/risa.70306</a></li>
<li>OECD. (2026). Agentic AI in organisations: Early insights from practitioner interviews. OECD Artificial Intelligence Papers, No. 65. OECD Publishing. <a href="https://doi.org/10.1787/1257a26f-en">https://doi.org/10.1787/1257a26f-en</a></li>
<li>Seufert, A. (2026). Agentic AI in management control systems: A decision architecture for governing AI agents. SSRN working paper 6716098. Posted 13 May 2026. <a href="https://doi.org/10.2139/ssrn.6716098">https://doi.org/10.2139/ssrn.6716098</a></li>
</ol>
