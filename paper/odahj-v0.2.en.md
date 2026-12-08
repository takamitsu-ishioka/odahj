---
title: "On-Demand and Ad Hoc Justice"
subtitle: "A Judicial Architecture for the Age of Artificial Intelligence"
author: "Kisaburo Yamada"
date: "8 December 2026"
lang: en-US
---

**Conceptual working paper — Version 0.2**

*Changes from Version 0.1.* Following the [review](../review/claude-review-v0.1.ja.md) and the [author's response](../response/author-response-v0.1.en.md), existing courts are retained and ODAHJ is proposed as an additional lower tier. This version also makes remote participation the default and gives the Ghost architecture an explicit institutional role. [Version 0.1](odahj-v0.1.en.md) is preserved as a historical document.

## Abstract

Discussions of artificial intelligence and justice usually ask how AI can help existing courts. This paper asks how judicial capacity itself could be supplied. It proposes On-Demand and Ad Hoc Justice (ODAHJ): an additional lower judicial tier, beneath the existing courts, in which a court is constituted for a single case and dissolved when its work is done. Adjudicators are drawn at random from a large pool of certified, compensated, part-time citizens whose defining competence is logical reasoning rather than specialist knowledge of existing law. They work remotely by default, so that constituting a court does not mean assembling people in a building. Every participant, whether a person, an organization or a machine, and the court itself can be wrapped in a *Ghost*: an AI layer that externally enables communication in natural language and internally reduces the computation its subject must perform. Ghosts allow much of the work of a case to proceed asynchronously, and allow a dissolved court's reasons to remain available for questioning. Decisions are left to human beings. The proposal also redefines responsibility in terms of restoration and prevention rather than retribution. These elements are modular and need not be adopted together. The paper describes a conceptual architecture, selected design decisions, safeguards still to be developed, and an evaluation strategy. It is a normative and engineering hypothesis, not a description of existing law or evidence of demonstrated performance.

**Keywords:** judicial architecture; on-demand justice; ad hoc courts; remote adjudication; artificial intelligence; Ghost architecture; logical reasoning; restorative justice; judicial independence; access to justice.

## 1. Introduction

The dominant question in discussions of AI and justice is how AI can assist judges, lawyers and existing courts. This question accepts the current organization of the judiciary as an invariant. It assumes that courts are permanent institutions staffed by professional judges and that technological progress should improve their throughput.

A different question is possible: if society were to design a judiciary today, with inexpensive access to AI-assisted reasoning, would it choose the same organizational architecture?

The function of a judicial system is not to maintain court buildings, professional positions or procedural complexity. It is to provide legitimate, impartial resolution of disputes, protect rights and respond to harm. Its institutional form is a means to those ends, not an end in itself.

This paper proposes separating judicial capacity from permanent judicial organizations. Society would maintain a large population of qualified citizens and constitute a judicial body for each case brought to the new tier. Participants would exercise judicial authority for the duration of their mandate and relinquish it once their assignment terminates. The existing courts, including conventional first-instance courts, would remain in place above this tier.

Such a proposal may suggest the image of jurors summoned to a courthouse again and again. That would indeed be slow and burdensome. ODAHJ is remote by default: adjudicators take part from home or any suitable place, much of the work is asynchronous, and preparation is carried out by Ghosts. The proposal depends on both conditions. Without them, forming a court for every case would likely cost more than it saves.

This change is analogous to dynamic resource allocation in computer systems. Resources that need not be permanently bound to an application can be acquired when required and released when no longer necessary. The analogy is organizational, not normative: people are rights-bearing subjects, not computational resources to be optimized without regard to their autonomy.

The proposed architecture rests on three separations:

1. Judicial capacity is separated from permanent judicial employment.
2. Judicial competence is separated from the accumulation of specialist knowledge of existing statutes and precedents.
3. Responsibility for restoration and prevention is separated from retribution.

These separations are independent. Each can be examined, adopted or rejected without the others, and evidence for one is not evidence for another. Remote participation and the Ghost layer are the means by which the first separation is expected to become affordable.

## 2. Ghost: AI as a Layer

### 2.1. The concept

The technological premise of this proposal is a conception of AI that differs from the conventional notion of an application.

> AI is not a tool but a layer surrounding an information-processing subject.

An information-processing subject may be a human being, an organization or a machine. The author calls the layer that wraps such a subject a *Ghost*. A Ghost has two functions.

| Function | Direction | What the Ghost does |
|---|---|---|
| **External** | Between its subject and others | Enables communication in natural language |
| **Internal** | Toward its subject | Reduces the computation the subject must perform |

**The external function.** Wrapped subjects share one interface: natural language. A citizen, a government office and a vehicle's control system can then question and answer one another without first agreeing on a specialized vocabulary, form or protocol. Each Ghost is both a general-purpose server, which answers on its subject's behalf, and a general-purpose client, which questions others.

**The internal function.** A Ghost takes over work that its subject would otherwise do: searching, reading, translating, comparing and drafting. What remains for a human subject is to wish, to choose and to take responsibility. The total amount of computation is not necessarily reduced; it is moved out of the subject. Checking a Ghost's work is itself computation, so the internal function succeeds only where checking costs less than doing.

Wrapping is recursive. An organization can be wrapped as a whole, and the people, departments and machines inside it can be wrapped in turn. Because every wrapped subject presents the same interface, others need not know what is inside. What looks like a human being using an AI may be, from another viewpoint, an AI with human beings and organizations inside it.

A Ghost does not replace human sovereignty. Every Ghost, including that of a machine, has an accountable human or organizational principal, who determines its objectives, authorizes consequential actions and remains able to observe, correct and stop it.

An early prototype for software development teams is publicly available [10]. It lets a colleague, or a colleague's AI agent, put questions to a developer's accumulated knowledge while the developer is absent. It has not been used in, or designed for, judicial proceedings.

### 2.2. Ghosts in a judicial proceeding

| Ghost | Subject or accountable principal | Role | Must not |
|---|---|---|---|
| Party's Ghost | A party | Helps articulate claims and goals; inspects evidence; answers procedural questions | Concede, settle or testify without the party's authorization |
| Adjudicator's Ghost | One adjudicator | Retrieves law and precedent; tests that adjudicator's reasoning; explains unfamiliar material | Decide, or exchange views with another adjudicator's Ghost before independent opinions are recorded |
| Machine's Ghost | The person or organization accountable for the machine | Answers questions about logs, design and operation | Replace the original data as evidence |
| Case Ghost | The ad hoc court as a body | Maintains the record; answers questions about it; after dissolution, explains the published reasons | Add findings or reasons that the court did not adopt; disclose sealed material or deliberations |

A party's Ghost, a machine's Ghost and the court's Ghosts may serve different principals and must be kept separate. None may silently alter the evidentiary record.

### 2.3. What the layer changes

**Assembly becomes optional (external function).** Many meetings exist to collect information that is scattered among their participants. When each participant's Ghost can answer questions about what its principal has submitted, clarification and the narrowing of issues can proceed without bringing everyone together. Hearings remain for what requires human presence: testimony, confrontation and the right to be heard.

**Non-specialists can take part (external and internal functions).** Legal and technical language can be rendered in ordinary language, and a party need not learn the court's vocabulary in order to be heard. An adjudicator can ask, at the moment of need, which norms may apply. This does not guarantee a correct or complete answer. Whether a person without legal training can notice what a Ghost has omitted is an open question, and one of the most important empirical tests of the proposal (Section 10).

**Adjudicators can concentrate on judgment (internal function).** If Ghosts do the searching, reading and cross-checking, a part-time adjudicator may be able to prepare a case in the limited time available. This is the mechanism by which ODAHJ could become affordable, provided that verifying a Ghost's work does not cost as much as doing it.

**Dissolution need not mean forgetting (external function).** A standing court retains memory in its staff. An ad hoc court has none. Its Case Ghost preserves the record, the findings, the rejected alternatives and the reasons in a form that parties, appellate judges and researchers can question after the panel has dissolved. Its answers are guides to the record, not supplementary judgments: where an answer and the written judgment differ, the judgment prevails. A Case Ghost does not reproduce the judgment that experienced judges acquire over a career.

### 2.4. Limits

A Ghost may be wrong, biased or manipulated, and wealthier parties may possess better ones. A minimum standard of Ghost must therefore be publicly available to every party, and no one may be required to use a Ghost in order to be heard. Operators of court Ghosts must be independent of the parties and the executive, and their systems must be open to audit. If all Ghosts share one underlying model, their agreement provides little evidence (Section 7).

## 3. Related Work and Boundaries of the Proposal

The constituent ideas of ODAHJ have identifiable antecedents. This proposal does not depend on a claim of chronological priority.

Ad hoc arbitration demonstrates that a dispute-resolution body can be constituted for a particular dispute under standing procedural rules. UNCITRAL's Arbitration Rules accommodate both institutionally administered and ad hoc proceedings [1]. ODAHJ differs in its intended institutional scope: it is a proposal for the ordinary public judiciary, rather than an extension of contractual arbitration.

Historical judicial arrangements also demonstrate the possibility of temporary adjudicative panels. Hadfield and Weingast describe case resolution by ad hoc panels in medieval Iceland [2]. That precedent is instructive in its differences as well. The judges were selected by chieftains, not by lot. Legal knowledge was held by a separate official, the Law Speaker, who memorized and recited the law and could declare its content with finality but did not adjudicate disputes. The arrangement separated those who judged from the one who knew the law. ODAHJ proposes a comparable separation, but gives its Ghosts no authority to declare the law.

The selection of judges from a certified candidate pool by lottery has been examined by Vandamme and Bello Hutt [3], particularly in the context of constitutional and higher courts. ODAHJ applies a related institutional separation in a new lower tier, with case-specific mandates and a substantially broadened qualification model.

Online dispute resolution research examines how digital systems can improve access, lower costs and facilitate resolution [4]. One operational precedent is the eBay India Community Court, described by Rule and Nagarajan, in which panels of 21 eligible members of the user community decided disputes over transaction feedback remotely [11]. It shows that remote decision by panels of non-professional adjudicators has been operated in practice, although for low-stakes private disputes under rules set by a company. ODAHJ is also remote by default, but it concerns public judicial authority and changes the constitution and duration of the adjudicative institution. Digitizing a permanent court would not constitute implementation of this proposal.

Research in artificial intelligence and law has formalized legal reasoning itself. PROLEG, developed by Satoh and colleagues, implements the Japanese theory of presupposed ultimate facts, which governs the burden of proof in civil litigation, as a logic program [12]; a later prototype translates natural-language facts into its formal input [13]. Such systems apply rules that experts have encoded in advance. ODAHJ does not assume that all relevant rules can be encoded, but a system of this kind could serve as one of the independent reasoning processes described in Section 7.

Restorative justice has developed methods centered on addressing harm and involving affected people, with safeguards for voluntary participation [5]. AI liability scholarship has likewise examined the difficulty of compensating victims where the operation of a complex system frustrates causal attribution [6]. ODAHJ incorporates these concerns but extends them into a general architectural proposal for judicial organization.

These bodies of work illuminate the design space. The contribution of this paper is to arrange temporary public courts, reasoning-based certification, remote participation, the Ghost layer, recovery-oriented adjudication and review by existing courts as modules of one institutional architecture.

## 4. The Objective of Justice: Recovery Rather Than Retribution

### 4.1. A forward-looking conception of responsibility

Conventional discussion of responsibility frequently mixes three distinct questions:

- What caused a harmful event?
- Who violated a duty or acted with a legally relevant state of mind?
- Who has an obligation or capacity to address the harm?

The answers need not identify the same entity. A manufacturer may have relevant technical knowledge, an operator may have exercised control, an insurer may possess the financial capacity to provide immediate relief, and a public institution may bear responsibility for addressing systemic risk.

The proposed normative shift is a redefinition of responsibility: from responding to past wrongdoing with deserved punishment, to restoring what has been damaged and preventing future harm. The moral characterization of a person is not required to identify an injury, establish causation, allocate lawful obligations or prevent a recurrence.

Responsibility should be understood as a positive obligation to participate in recovery. Recovery includes restitution, compensation, rehabilitation, restoration of rights or legitimate expectations, and measures to preserve safety.

This does not abolish findings of intent, negligence, coercion or unlawful conduct. Those findings can have evidentiary and legal consequences without requiring that an individual be characterized as intrinsically bad. Nor does it require victims to forgive, reconcile with or directly encounter those who harmed them.

### 4.2. Recovery as constrained path exploration

The adjudicative problem is to identify one or more feasible paths from the observed situation toward acceptable future states, within constitutional and legal constraints and on the basis of evidence that may be uncertain or contested.

A path consists of ordered interventions: stopping continuing harm, securing evidence, delivering emergency aid, investigating causes, assigning obligations, compensating losses and monitoring implementation, as appropriate to the case.

The goal need not be unique. Affected persons may have different goals, and some losses cannot be reversed. Death, for example, cannot be remedied in the literal sense. The feasible recovery space may nevertheless include material support, acknowledgment of harm, protection of surviving dependants and prevention of comparable future events.

No universal numerical utility function is assumed. Competing recovery paths should instead be compared in terms of rights compatibility, feasibility, anticipated consequences, burden distribution and the preferences of affected persons. When these criteria conflict, their conflict requires explicit human judgment.

### 4.3. Protection without retribution

A recovery-oriented judiciary must also address prospective harm. Protective restrictions may be necessary where a credible risk is established. Their justification is prevention and protection, not the infliction of suffering as an end in itself.

Any coercive restriction must have an independent legal basis, satisfy applicable evidentiary standards, be necessary and proportionate, and remain subject to review. A prediction generated by AI is never by itself sufficient to justify deprivation of liberty. The recovery objective does not override the rights of accused persons.

Preventive restraint carries a danger that retributive punishment does not: without a fixed term, it may continue for as long as a risk is believed to exist. Any such measure must therefore be reviewed periodically, and at the request of the affected person, by a court that may be constituted on demand. The authority seeking continuation bears the burden of justification. The legal limits on such measures remain to be designed, and until they are, ODAHJ courts should not impose them.

## 5. Institutional Architecture

ODAHJ adds one tier to the existing judiciary.

| Level | Organizational form | Change |
|---|---|---|
| Supreme Court | Permanent | None required |
| High courts | Permanent | None required |
| Existing lower courts | Permanent | None required; urgent protection remains available here |
| ODAHJ courts | Case-specific, temporary, remote by default | New |

The precise jurisdiction of the new tier and the routes of review must be established by law. Retaining the existing courts does not imply that their present form is optimal; it allows the new tier to be observed at limited risk. Standing administrative services may maintain certification, intake, records, facilities and the allocation infrastructure, but possess no authority to determine the merits of a case.

An ad hoc court is not a special tribunal invented by an executive authority to secure a preferred outcome. The term refers to the temporary composition of an ordinary judicial body under a pre-existing, publicly established jurisdictional and procedural framework. Its mandate is conferred through that framework, and it must be independent of both the executive and the parties.

### 5.1. On-demand constitution and dissolution

A case-specific court is constituted according to a legally authorized allocation mechanism after a judicial need arises. It receives a defined jurisdiction, evidentiary record, temporary authority and procedural obligations. Once judgment is issued and outstanding procedural duties are discharged or transferred, the panel dissolves. Ad hoc does not mean short-lived: a court whose responsibilities last for years may exist for years.

The dissolution of the panel does not erase its obligations, judgment or records. Execution of the judgment, monitoring of recovery, correction of clerical errors and appellate review remain possible through standing services or a successor body constituted according to law, and the Case Ghost remains available to explain the record (Section 2.3).

The system preserves public judicial authority and continuity without requiring every instance of that authority to be embodied permanently in an organizational unit.

### 5.2. Certification rather than occupation

The author envisions a population of several million eligible adjudicators. This figure indicates a scale, not a calculated demand or a staffing target; participation would be determined by individual choice. ODAHJ adjudicators would serve on a compensated part-time, assignment-specific basis, rather than holding permanent judicial posts.

Certification is not an examination of a person's ability to memorize the existing legal corpus. It is an evaluation of reasoning competence: the ability to distinguish observations from hypotheses, detect contradictions and missing premises, assess evidentiary reliability, compare explanations and reason under uncertainty.

Additional minimum competencies are required for the legitimate exercise of judicial power: knowledge of procedural rights and role boundaries, impartiality, the ability to recognize conflicts of interest, and the capacity to explain decisions. These are not substitutes for reasoning expertise, but essential conditions for applying it.

Specialist lawyers, domain experts and AI systems may provide knowledge when necessary. Their contributions must remain open to challenge. A person does not become a qualified adjudicator merely by consulting an AI.

The envisioned qualification is a new public judicial credential and is not identical to an existing legal-profession license.

### 5.3. Assignment and independence

Adjudicators are selected by a mechanical random draw from eligible, available candidates. Eligibility and disqualification conditions are defined in advance, the draw is auditable, and no official has discretion to choose a preferred adjudicator. If a selected candidate has a disqualifying conflict of interest, a new draw is held. Because participation is remote, the draw need not be limited to people living near a courthouse. Panel size may vary with complexity, stakes and lawfully defined procedural requirements.

Adjudicators should be remunerated according to a public schedule that does not depend on the outcome, the number of convictions, the amount awarded or the satisfaction of a paying party. Their independence within an active assignment must be protected against arbitrary removal and the threat of losing future assignments for unpopular decisions.

The qualification thresholds, panel size and remuneration are implementation choices to be tested and legislated before judicial powers are exercised.

### 5.4. Remote by default

The default place of an ODAHJ court is a secure network, not a building.

- **Written and asynchronous first.** Submissions, questions and replies are exchanged without requiring simultaneous attendance. An adjudicator can examine the record within an allotted period.
- **Live sessions when needed.** Testimony and oral argument take place by video where they are material or where a party is entitled to them.
- **In person by exception.** A session is held physically where the law requires it, where identity, coercion or the reliability of testimony cannot be adequately assessed at a distance, or where a participant cannot reasonably take part online.

Remote operation is expected to reduce travel, scheduling and facility costs and to widen the pool of available adjudicators. It also introduces risks: impersonation, off-screen coaching or intimidation, recording and disclosure of confidential material, unequal access, and reduced public visibility of proceedings. Identity verification, secure access, supervised locations for vulnerable or contested testimony, and lawful arrangements for public observation are therefore conditions of operation, not optional additions. Whether remote proceedings satisfy constitutional guarantees of public trial must be determined for each jurisdiction.

## 6. A Judicial Case Lifecycle

The operational model consists of seven stages.

1. **Initiation.** A person or authorized public authority submits a claim, with the help of a Ghost if desired. Accessible human-assisted and non-digital channels remain available. Urgent matters are handled by the existing courts.
2. **Constitution.** An independent service confirms jurisdiction under rules fixed in advance, draws the adjudicators at random, screens conflicts of interest and issues the case-specific mandate. Adjudicators are connected remotely, and a Case Ghost is created. Parties may raise objections through a defined procedure.
3. **Observation.** The court obtains and preserves evidence. Primary records are distinguished from allegations, summaries and model-generated interpretations. Each party receives a meaningful opportunity to inspect and challenge the evidence, subject to lawful restrictions. Ghosts help clarify submissions and narrow the issues, largely asynchronously.
4. **Independent exploration.** Each adjudicator, assisted by a separate Ghost, and where useful other reasoning processes, construct explanatory accounts and possible recovery paths. They record premises, evidence references, uncertainties and alternative branches rather than presenting only a preferred answer.
5. **Adjudication.** Human adjudicators examine the competing accounts and proposals. The resulting decision states findings, applicable authority, unresolved uncertainty, chosen remedies and reasons for rejecting material alternatives.
6. **Execution and observation.** Responsible actors carry out the judgment. Authorized services monitor compliance and the actual effects of recovery measures. Failure to implement the decision triggers a defined enforcement or review process.
7. **Closure or review.** The panel relinquishes its authority once its duties are complete. The record and the Case Ghost are preserved for review by the existing courts. Where legally permitted, genuinely new evidence may justify reopening the matter.

The case is the unit of ordinary adjudicative authority. It is not the unit of evidentiary retention or constitutional accountability.

## 7. Independent Reasoning and Convergence

An important risk of AI-supported adjudication is that a fluent explanation may be mistaken for a valid inference. The court must not delegate correctness to the confidence expressed by a language model.

The author's methodological principle, *Don't Judge. Converge* (DJC), proposes independent exploration and comparison before adoption of a result. For a common evidentiary input, different reasoning processes generate explanatory accounts and candidate outcomes independently. The processes may use different models, representations or methods. Their results are then compared.

Agreement supports provisional confidence, not proof. Different implementations may reproduce the same error because they share incomplete evidence, biased assumptions or training data. Disagreement is useful because it reveals material premises and conclusions that merit further examination.

In a judicial context, convergence must therefore be combined with adversarial scrutiny, explicit burdens of proof and human accountability. If explorations do not converge, the decision of human adjudicators is not a failure of the process but an intended part of it. A minority account cannot be discarded merely because several AI systems agree against it. Nor may a higher confidence score replace the legally applicable standard of proof.

Every consequential inference should be traceable to its evidentiary foundation or identified as a hypothesis. Deterministic operations, such as document hashing, chronology construction or arithmetic checks, should be implemented as reproducible software where feasible. Non-deterministic analysis should be explicitly identified as such.

A judicial Ghost should preserve the provenance of outputs, the relevant model and configuration versions, inputs, tool actions and user interventions. The decision record must contain intelligible public reasons; it need not expose private model internals or legally protected data. As with a human judge, what must be open to scrutiny is the justification offered for a conclusion, not the mental or computational process that first suggested it.

## 8. Constitutional Constraints and Legal Predictability

Ad hoc institutions must not be confused with ad hoc law. The fact that a court is constituted after an event does not justify creating retrospective grounds for punishment or removing procedural rights.

The International Covenant on Civil and Political Rights establishes requirements for impartial, independent tribunals founded in law, fair proceedings, the presumption of innocence and protection against retrospective criminal punishment [7]. The UN Basic Principles on the Independence of the Judiciary also address judicial qualifications, ordinary legal procedures, independent appointment and tenure safeguards [8].

Japan presents a concrete constitutional design challenge. Article 76 prohibits extraordinary tribunals and requires judicial independence and adherence to the Constitution and laws. Article 80 establishes appointment and fixed-term conditions for lower-court judges [9]. The proposed case-only mandate and qualification regime cannot simply be assumed compatible with these provisions. Comprehensive implementation in Japan would require legal reform and may require constitutional amendment. The necessary scope of reform is a matter for independent constitutional analysis.

The design must therefore preserve the following institutional invariants:

- **Legality:** authority, jurisdiction, permissible remedies and essential procedures established before the case;
- **Independence:** no executive, party or commercial influence over the adjudicative outcome;
- **Fairness:** notice, access to counsel, the ability to contest evidence and equal procedural opportunity;
- **Consistency of reasons:** identical outcomes are not required merely because cases fall in the same category, but reasons must be logically consistent and material divergence must be explained;
- **Reviewability:** independent appeal and remedies for judicial error;
- **Accountability:** ascertainable human responsibility for decisions and lawful consequences for abuse of office;
- **Accessibility and privacy:** meaningful accommodation of language, disability and digital access needs, together with protection of sensitive records.

These constraints are not a defense of the status quo. They distinguish the institutional structure that may be dynamically allocated from the rights that must endure across individual cases.

The existing courts remain the mechanism for correcting and coordinating legal reasoning, including decisions in which ODAHJ experimentation or individualization exceeds authorized bounds. Case experience may inform prospective legislative revision; it cannot substitute for democratically authorized change.

## 9. Illustrative Scenario: Harm Involving an Opaque System

Consider a hypothetical road collision in which the available information is initially insufficient to determine whether unsafe human operation, a defective control system or their interaction caused severe harm.

A recovery-oriented response does not have to delay all assistance until final causal attribution. Subject to an established compensation framework, victims can receive emergency and continuing relief while evidence is preserved and examined. An ad hoc court can be constituted to adjudicate contested facts and obligations.

Investigators and parties can question the vehicle in ordinary language through its Ghost, but the Ghost is maintained by a party with an interest in the outcome, so its answers are claims to be checked against the original data. Independent reasoning processes analyze sensor logs, vehicle inspection results, testimony, maintenance records and other evidence. One explanation attributes the event to operator behavior; another to a technical defect; a third considers interacting causes. The relevant hypotheses and their evidentiary weaknesses remain visible.

The court distinguishes immediate assistance from contested liability. It evaluates what the evidence establishes and allocates ultimate obligations only on a legally valid basis. If a product defect is established, appropriate corrective measures may extend beyond compensation to addressing the technical failure. If a claimant or defendant contests the decision, the preserved record enables appellate review.

This scenario is illustrative; it makes no claim about the cause of any historical accident. It demonstrates the separation between the recovery of affected persons and the investigation of who or what caused an event.

Early relief is equally possible under permanent courts. The scenario illustrates a module of the proposal, not an advantage unique to ad hoc courts.

## 10. Scalability and Evaluation

The proposed architecture adds a distributed pool of potential adjudicative capacity to the existing judiciary. Its capacity is elastic in principle, not unlimited in practice.

A simple planning model is:

C = N × a × h / k

where C is the available team-hours of adjudication in a given period, N is the certified population, a is the proportion available in that period, h is the average available hours per participating adjudicator, and k is the average number of adjudicators concurrently assigned to a team.

This idealized expression is an upper-level resource estimate. It ignores scheduling conflicts, training costs, case duration variability, support staff and appellate congestion. It cannot establish that a population of several million is necessary or sufficient. Those quantities require observation.

The appropriate comparison is end-to-end institutional performance, not simply the speed of first decisions, and the appropriate comparator is an AI-assisted conventional court rather than today's court unchanged. A study should examine:

- waiting time, total case duration and the distribution of extreme delays;
- accessibility, direct costs and unmet legal needs, including for disadvantaged parties;
- quality and traceability of evidentiary reasoning;
- consistency across comparable cases and the nature of unexplained divergence;
- appellate reversals, remands, identified rights violations and correction costs;
- actual delivery of compensation, protective measures or other remedies;
- recurrence of harm, unintended consequences and the effects on participants;
- independence, conflicts of interest, and both human and AI-related failure modes;
- the effects of remote participation and of Ghosts on access, credibility assessment, security and public confidence.

No single aggregate score can establish the success of a judicial system. Quantitative indicators must be supplemented by case-level qualitative observation, and procedural rights must not be traded away for throughput.

Four testable hypotheses follow:

**H1.** A sufficiently broad and reliably available pool of certified adjudicators can reduce waiting time and unmet demand without sacrificing procedural protections.

**H2.** Reasoning-qualified adjudicators supported by independently operating AI systems can match or improve the quality of reasoned decisions achieved by conventional professional adjudication in appropriately bounded case classes.

**H3.** Recovery-oriented processes can reduce delays to effective assistance and improve the delivery of remedies without requiring findings of moral blame or weakening legally necessary causal and evidentiary determinations.

**H4.** Remote, Ghost-supported proceedings can reduce the total time and cost demanded of parties and adjudicators, compared with in-person panels, without reducing their ability to understand, be heard and challenge evidence.

Each hypothesis may be false. Testing H2 in particular requires independent legal and evidentiary assessment rather than treating AI agreement or appellate affirmation as an infallible ground truth. One direct test is to introduce deliberate omissions, false premises and invalid inferences into the output of Ghosts in simulated cases, and to observe whether adjudicators detect them.

## 11. Migration Strategy and Failure Modes

Because the existing courts are retained, ODAHJ can be introduced, observed and withdrawn in stages.

A first phase could use consent-based dispute resolution or simulated cases, comparing independent panel outcomes without transferring coercive authority. A second phase could involve narrowly defined, legislatively authorized civil matters with robust review and continued access to existing judicial mechanisms. Expansion would depend on independently assessed outcomes. Criminal proceedings and serious restrictions of rights demand particularly stringent evidence, safeguards and prior authorization.

Likely failure modes include inconsistent reasoning, capture of the candidate pool, selection bias, insufficient availability, conflicts of interest, overreliance on Ghosts, unequal quality of Ghosts, impersonation or coercion in remote sessions, common-mode errors, fabricated evidence, disclosure of sensitive material and migration of bottlenecks to appeals and enforcement.

Several countermeasures follow directly from the architecture: auditable assignment procedures, protected compensation, transparent recusal rules, qualified legal and technical support, independent verification of evidence, accessible non-AI and in-person alternatives, preservation of primary records, and appeal routes with sufficient capacity. Effective anti-discrimination measures and an independent mechanism for complaints concerning judges are also necessary.

The model must be discontinued or revised where such measures cannot sustain independence, fairness and effective relief. Low cost alone is not a sufficient reason to deploy it.

This paper does not specify a complete constitution, criminal code, compensation scheme, qualification examination or production software implementation. It identifies those artifacts as subsequent engineering, legal and political research tasks. The exact distribution of recovery obligations, permissible coercive measures and transition of existing courts remains open to democratic decision and independent evaluation.

## 12. Conclusion

The institutional structure of justice should not be identified with its purpose. Permanent courts staffed by a relatively small class of professional adjudicators are one way of providing judicial capacity. They are not the only conceivable way.

Artificial intelligence makes it possible to reconsider the cost of specialized knowledge processing and, consequently, the organizational form through which judicial authority is exercised. This paper proposes adding, beneath the existing courts, a tier of courts constituted on demand and remote by default, whose randomly drawn and compensated adjudicators are certified primarily for reasoning competence. Ghosts let people, organizations and machines communicate in natural language, reduce the work that each must do, and keep a court's reasons open to question after the court itself is gone.

Its governing normative shift is from retribution to restoration and prevention. The judiciary should identify harm, understand causation, determine lawful obligations, and explore feasible paths toward a better state. The objective is not to eliminate accountability, but to give it an operational meaning.

The human responsibilities that remain central to this architecture are threefold: to wish, to choose, and to take responsibility. AI can assist in exploring paths and executing authorized decisions. It cannot replace human sovereignty or relieve society of the obligation to respond to the consequences of its decisions.

The essential design proposition can be stated succinctly:

> Maintain the capacity to constitute a court whenever justice is necessary.

## References

[1] United Nations Commission on International Trade Law (UNCITRAL). (2010, with subsequent versions). *UNCITRAL Arbitration Rules*. https://uncitral.un.org/en/texts/arbitration/contractualtexts/arbitration

[2] Hadfield, G. K., & Weingast, B. R. (2013). Law without the state: Legal attributes and the coordination of decentralized collective punishment. *Journal of Law and Courts*, 1(1), 3–34. https://lawweb.usc.edu/centers/class/class-workshops/cleo-working-papers/documents/C13_10_paper.pdf

[3] Vandamme, P.-É., & Bello Hutt, D. (2021; first published online 2020). Selecting constitutional judges randomly. *Swiss Political Science Review*, 27(1), 107–127. https://doi.org/10.1111/spsr.12416

[4] Rule, C. (2020). Online dispute resolution and the future of justice. *Annual Review of Law and Social Science*, 16, 277–292. https://doi.org/10.1146/annurev-lawsocsci-101518-043049

[5] United Nations Office on Drugs and Crime (UNODC). (2020). *Handbook on Restorative Justice Programmes* (2nd ed.). United Nations. https://www.unodc.org/documents/justice-and-prison-reform/20-01146_Handbook_on_Restorative_Justice_Programmes.pdf

[6] Vellinga, N. E. (2024). Rethinking compensation in light of the development of AI. *International Review of Law, Computers & Technology*, 38(3), 391–412. https://doi.org/10.1080/13600869.2024.2324554

[7] United Nations. (1966). *International Covenant on Civil and Political Rights*, Arts. 14–15. https://www.ohchr.org/sites/default/files/ccpr.pdf

[8] United Nations. (1985). *Basic Principles on the Independence of the Judiciary*. A/CONF.121/22/Rev.1. https://hrlibrary.umn.edu/instree/i5bpij.htm

[9] Japan. (1946). *The Constitution of Japan*, Arts. 76–82. House of Councillors, English translation. https://www.sangiin.go.jp/eng/law/tcoj/index.htm

[10] Yamada, K. *Ghost* [Software repository]. https://github.com/takamitsu-ishioka/ghost (see also *Ghost's Place in Civilization*, https://github.com/takamitsu-ishioka/ghost/blob/master/docs/civilization.md)

[11] Rule, C., & Nagarajan, C. (2011). Crowdsourcing dispute resolution over mobile devices. In *Mobile Technologies for Conflict Management: Online Dispute Resolution, Governance, Participation*. https://www.colinrule.com/writing/mobile.pdf

[12] Satoh, K., Asai, K., Kogawa, T., Kubota, M., Nakamura, M., Nishigai, Y., Shirakawa, K., & Takano, C. (2011). PROLEG: An implementation of the presupposed ultimate fact theory of Japanese civil code by PROLOG technology. In *New Frontiers in Artificial Intelligence*, Lecture Notes in Computer Science, 153–164. https://doi.org/10.1007/978-3-642-25655-4_14

[13] Nguyen, H.-T., Nishino, F., Fujita, M., & Satoh, K. (2022). An interactive natural language interface for PROLEG. In *Legal Knowledge and Information Systems*, Frontiers in Artificial Intelligence and Applications. https://doi.org/10.3233/faia220484

## Author's note

The conceptual proposal originates in Kisaburo Yamada's dialogue with an AI assistant on 8 December 2026. Version 0.2 was drafted with Claude, which also wrote the review of Version 0.1. Generative AI assisted in drafting the manuscript, surveying selected related literature and elaborating candidate operational safeguards. The literature review is selective rather than systematic. This working paper reports no empirical experiments, and its detailed implementation choices remain subject to the author's review. It makes no claim of historical priority.
