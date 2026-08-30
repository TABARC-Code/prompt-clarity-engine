# Instruction Keyword Taxonomy

Full categorised reference for `prompt-clarity-engine`. Read the category (or categories) that
match the operation you're reconstructing a prompt around — this file is a lookup table, not a
document to read start to finish for every job.

---

## 1. Reading and inspection

How closely to examine material before doing anything else.

| Keyword | What it usually means |
|---|---|
| Read | Examine the supplied material before responding |
| Review | Examine for quality, relevance, consistency or problems |
| Inspect | Look closely at specific details, structures or components |
| Examine | Study carefully before explaining or judging |
| Survey | Gain a broad overview without inspecting every detail |
| Scan | Search quickly for particular terms, features or errors |
| Parse | Break structured material into identifiable parts |
| Trace | Follow an idea, dependency, event or change through the material |
| Locate | Find a specific passage, rule, item or piece of information |
| Observe | Report what is present with minimal interpretation |

*Read* is neutral, *review* implies judgement, *inspect* suggests closer scrutiny — the
distinction is worth preserving rather than treating the three as interchangeable.

## 2. Extraction and retrieval

Pulling information out rather than explaining it.

| Keyword | What it usually means |
|---|---|
| Extract | Pull out specified facts, rules, names, figures or passages |
| Identify | Find important features, patterns, risks, gaps or errors |
| List | Present items with little or no explanation |
| Collect | Gather relevant information from one or more sources |
| Capture | Preserve useful information in a reusable form |
| Isolate | Separate a particular element from surrounding material |
| Select | Choose information meeting stated criteria |
| Filter | Remove irrelevant or disallowed information |
| Retrieve | Find and return requested information |
| Tabulate | Arrange extracted material into a table |
| Index | Create a reference showing where information appears |
| Catalogue | Record items systematically, often with descriptions or metadata |

Extract = pull out. Identify = find and name. Catalogue = record systematically. Index = make
navigable later. Four different jobs, one lazy substitute ("process").

## 3. Summarisation and compression

| Keyword | What it usually means |
|---|---|
| Summarise | Reduce material to its essential points |
| Condense | Shorten while preserving central meaning |
| Abstract | Compact overview of purpose, method and findings |
| Outline | Present the main structure without full detail |
| Distil | Reduce complex material to its most useful principles |
| Compress | Make material substantially shorter |
| Paraphrase | Restate the same meaning in different language |
| Simplify | Make something easier to understand |
| Translate | Convert into another language or representational form |
| Recap | Briefly restate information already discussed |

A summary tends to follow the source's own order. A distillation doesn't have to — it can
reorganise around what actually matters. Worth specifying which one you want.

## 4. Analysis and interpretation

Moving beyond retrieval into working out how the parts fit together.

| Keyword | What it usually means |
|---|---|
| Analyse | Break into parts and explain relationships or causes |
| Interpret | Explain likely meaning or significance |
| Explain | Make a concept, process or result understandable |
| Infer | Draw a conclusion that is supported but not directly stated |
| Deduce | Reach a conclusion through logic |
| Diagnose | Identify the likely cause of a problem |
| Deconstruct | Break something apart to expose how it works |
| Contextualise | Explain in relation to a wider setting |
| Characterise | Describe defining qualities |
| Model | Represent how a system, process or concept works |
| Map | Show relationships, stages, dependencies or connections |
| Trace causality | Identify how one event or decision leads to another |

*Interpret* suits ambiguous material. *Diagnose* suits faults and system behaviour. *Map* beats
prose when relationships matter more than explanation.

## 5. Synthesis and integration

The most useful category, and the one most often blurred.

| Keyword | What it usually means |
|---|---|
| Synthesise | Combine information into a coherent new understanding |
| Integrate | Incorporate new material into an existing system or document |
| Consolidate | Merge overlaps and remove duplication |
| Reconcile | Resolve conflicting information where evidence permits |
| Unify | Bring separate elements into one consistent framework |
| Combine | Join material without necessarily resolving differences |
| Merge | Join multiple sources or versions into one output |
| Cross-reference | Connect related information found in different places |
| Correlate | Identify meaningful relationships between separate pieces |
| Triangulate | Compare several sources to find the most reliable conclusion |
| Normalise | Convert inconsistent terminology or formats to a common standard |
| Harmonise | Make related rules, styles or systems work together |

Merge joins. Consolidate joins and deduplicates. Integrate places new material inside an existing
structure. Synthesise builds a broader understanding from several sources. Reconcile deals with
disagreement. Harmonise makes the result work together afterwards.

## 6. Comparison and relationship mapping

| Keyword | What it usually means |
|---|---|
| Compare | Identify similarities and differences |
| Contrast | Focus mainly on differences |
| Differentiate | Explain how apparently similar things differ |
| Relate | Explain how elements connect |
| Cross-check | Compare information from separate places for consistency |
| Benchmark | Compare performance against a standard or reference point |
| Rank | Place items in order using defined criteria |
| Cluster | Group items by shared characteristics |
| Classify | Assign items to defined categories |
| Associate | Identify connections between items or ideas |
| Distinguish | Preserve important boundaries between concepts |

Don't ask a model to "compare" without criteria unless a broad, undirected comparison is
genuinely the goal — otherwise it will compare whatever happens to be most obvious.

## 7. Evaluation and judgement

| Keyword | What it usually means |
|---|---|
| Evaluate | Judge quality or effectiveness against stated criteria |
| Assess | Estimate condition, value, risk or suitability |
| Critique | Identify strengths, weaknesses, assumptions and limitations |
| Appraise | Make a structured judgement of value or quality |
| Rate | Assign a score using a scale |
| Score | Apply numerical or categorical measures |
| Prioritise | Order items by importance, urgency or usefulness |
| Recommend | Select the strongest option and explain why |
| Justify | Give reasons and evidence for a decision |
| Defend | Present the strongest case for a position |
| Challenge | Test whether a claim or assumption survives scrutiny |
| Stress-test | Examine behaviour under difficult or unusual conditions |
| Interrogate | Question the assumptions and logic behind a claim or system |
| Weigh | Balance competing benefits, risks and costs |

Evaluation needs criteria. Without them, "best" is usually just a guess wearing a tie.

## 8. Verification and validation

Often used as synonyms. They aren't.

| Keyword | What it usually means |
|---|---|
| Verify | Check whether facts, calculations, references or claims are correct |
| Validate | Confirm an output meets requirements or serves its purpose |
| Fact-check | Check factual claims against reliable evidence |
| Cross-verify | Confirm a claim using more than one source or method |
| Test | Check behaviour under defined conditions |
| Audit | Systematically inspect an entire system or body of work |
| Check | Perform a general correctness review |
| Proofread | Find spelling, grammar and punctuation errors |
| Lint | Check against mechanical rules or conventions |
| Recalculate | Repeat calculations independently |
| Replicate | Repeat a method to see if it produces the same result |
| Confirm | Establish whether a particular condition is true |
| Falsify | Try to prove a claim wrong rather than merely support it |

Verification asks: was it built or stated correctly? Validation asks: is it the right thing for
the intended purpose? A technically correct answer can still fail the actual brief.

## 9. Risk, failure and error detection

Shifts the model from helpful collaborator to suspicious inspector — useful when optimism is the
enemy.

| Keyword | What it usually means |
|---|---|
| Detect | Find errors, anomalies or unexpected behaviour |
| Flag | Clearly mark issues that need attention |
| Diagnose | Determine the likely cause of a problem |
| Troubleshoot | Investigate and resolve a practical fault |
| Audit | Inspect systematically for problems or omissions |
| Stress-test | Test under extreme or unusual conditions |
| Red-team | Deliberately search for weaknesses or exploits |
| Challenge assumptions | Test whether underlying beliefs are justified |
| Find edge cases | Identify unusual conditions where the system may fail |
| Identify failure modes | Describe the ways a system could break |
| Assess risk | Estimate likelihood and severity of failures |
| Trace regressions | Find where a later change damaged earlier behaviour |
| Check cascades | Identify secondary problems caused by a change |
| Check dependencies | Determine which other components are affected |

*Trace regressions* and *check cascades* stop a model treating each edit as if it exists in a
vacuum — particularly valuable for technical work.

## 10. Organisation and structure

| Keyword | What it usually means |
|---|---|
| Organise | Arrange material into a clearer order |
| Structure | Create a deliberate hierarchy or framework |
| Categorise | Group information by type or purpose |
| Classify | Assign items to predefined categories |
| Sequence | Arrange steps or events in order |
| Prioritise | Arrange items by importance or urgency |
| Group | Place related items together |
| Nest | Arrange material into parent and child levels |
| Index | Create a navigable reference structure |
| Tag | Attach labels for retrieval or classification |
| Format | Present information in a specified form |
| Modularise | Divide a large system into reusable parts |
| Normalise | Standardise inconsistent terms, structures or formats |

A model will often follow the order of the source material unless told not to — "organise by
theme rather than source order" is a single instruction that can rescue a weak synthesis.

## 11. Creation and development

| Keyword | What it usually means |
|---|---|
| Generate | Create new material from requirements |
| Draft | Produce an initial working version |
| Develop | Expand an idea into a fuller form |
| Design | Create a planned structure or solution |
| Construct | Build from defined components |
| Formulate | Express an idea, rule or solution precisely |
| Propose | Present one or more possible solutions |
| Invent | Create something substantially new |
| Ideate | Generate several possible concepts or directions |
| Prototype | Produce an early version for testing |
| Specify | Define requirements or behaviour precisely |
| Architect | Design the high-level structure of a complex system |
| Operationalise | Turn an abstract idea into a practical process |
| Instantiate | Produce a concrete example from a general model |
| Simulate | Model how something may behave under defined conditions |

*Instantiate* is one of the best words available when a model keeps explaining a framework but
never shows what a finished example looks like.

## 12. Rewriting and transformation

Altering existing material rather than creating from nothing.

| Keyword | What it usually means |
|---|---|
| Rewrite | Produce a new version with improved language or structure |
| Revise | Make meaningful changes to an existing version |
| Refine | Improve without rebuilding unnecessarily |
| Edit | Correct or improve selected parts |
| Restructure | Change organisation while preserving content |
| Reframe | Present the same subject from a different perspective |
| Adapt | Modify for another audience, purpose or format |
| Convert | Change from one format or representation to another |
| Transform | Make a broader change in form or function |
| Expand | Add useful development or explanation |
| Condense | Reduce length while preserving meaning |
| Simplify | Make easier to understand |
| Formalise | Make wording or structure more rigorous |
| Humanise | Make language sound more natural |
| Localise | Adapt wording and conventions for a region |
| Standardise | Make terminology or presentation consistent |

A good rewrite instruction states what should change and what must survive, or the model may
polish the paintwork and quietly remove the staircase.

## 13. Implementation and execution

Moving from theory into use.

| Keyword | What it usually means |
|---|---|
| Implement | Turn requirements into a working system or output |
| Execute | Carry out the defined steps |
| Apply | Use a method, rule or framework on supplied material |
| Operationalise | Convert an idea into a usable process |
| Deploy | Put a completed system into use |
| Configure | Set parameters for a specific purpose |
| Instantiate | Create a working instance from a specification |
| Populate | Fill a structure with content or data |
| Migrate | Move information or behaviour into a new system |
| Automate | Replace manual steps with a repeatable process |
| Orchestrate | Coordinate several processes or components |
| Enforce | Ensure rules are followed consistently |

"Implement" implies action, not explanation. If the model can't actually execute the task, ask
for an implementation plan, specification or code instead.

## 14. Iteration and improvement

Useful when one pass won't be enough.

| Keyword | What it usually means |
|---|---|
| Iterate | Improve through repeated review and correction |
| Refine | Improve precision, quality or usability |
| Optimise | Improve performance according to criteria |
| Calibrate | Adjust behaviour against a reference or target |
| Tune | Make smaller adjustments to improve results |
| Rework | Substantially revise weak material |
| Correct | Fix known errors |
| Repair | Restore broken behaviour or structure |
| Strengthen | Improve weak reasoning, evidence or implementation |
| Extend | Add capabilities without replacing the core |
| Generalise | Make a solution work across more cases |
| Harden | Make a system more resistant to failure or misuse |
| Simplify | Remove unnecessary complexity |
| Deduplicate | Remove repeated content or functionality |

Iteration needs a stopping condition, or "keep improving" becomes endless cosmetic tinkering.

## 15. Scope and constraint control

Where the fences are.

| Keyword | What it usually means |
|---|---|
| Preserve | Keep specified meaning, details or structures unchanged |
| Retain | Keep particular content in the output |
| Exclude | Deliberately leave out defined material |
| Omit | Remove or avoid including something |
| Limit | Restrict scope, length or quantity |
| Constrain | Require the output to remain within stated boundaries |
| Focus on | Give priority to a particular subject |
| Ignore | Do not use specified material |
| Use only | Restrict to supplied sources or methods |
| Do not infer | Prevent conclusions beyond explicit evidence |
| Do not invent | Prevent unsupported detail |
| Preserve uncertainty | Keep unresolved ambiguity visible |
| Maintain compatibility | Avoid breaking an existing system |
| Minimise changes | Make only the necessary changes |
| Remain within scope | Avoid unrelated additions |

Negative constraints work better paired with a positive one. Weak: "don't ramble." Better: "keep
each section focused on one function, and limit examples to those that clarify implementation."

## 16. Evidence and reasoning

Makes conclusions easier to inspect.

| Keyword | What it usually means |
|---|---|
| Cite | Provide the source supporting a claim |
| Attribute | State where information or an idea came from |
| Support | Provide evidence or reasoning |
| Substantiate | Strengthen a claim with adequate evidence |
| Demonstrate | Show a claim is true through evidence or example |
| Show your basis | Explain what supports the conclusion |
| Separate fact from inference | Distinguish direct evidence from interpretation |
| State assumptions | Make necessary assumptions explicit |
| State confidence | Indicate certainty or uncertainty |
| Qualify | Add limits or conditions to avoid overstatement |
| Source | Find supporting references |
| Ground | Base the response in supplied or verified information |

"Separate verified facts, reasonable inferences and unsupported possibilities" is a single line
that noticeably improves trustworthiness.

## 17. Decision-making

| Keyword | What it usually means |
|---|---|
| Recommend | Choose the strongest option and explain why |
| Select | Choose using defined criteria |
| Prioritise | Decide what should be addressed first |
| Rank | Order options from strongest to weakest |
| Shortlist | Reduce many options to a smaller group |
| Eliminate | Remove options that fail requirements |
| Decide | Reach a conclusion using the supplied criteria |
| Resolve | Settle a defined question or conflict |
| Optimise for | Make one objective the priority |
| Balance | Consider several competing objectives |
| Trade off | Explain what is gained and lost by each choice |

A recommendation without trade-offs is often just a sales pitch — ask for the losses, not only
the gains.

## 18. Planning and process

| Keyword | What it usually means |
|---|---|
| Plan | Define the steps required to reach an outcome |
| Sequence | Put actions in the correct order |
| Schedule | Assign actions to times or stages |
| Decompose | Divide a large task into manageable parts |
| Scope | Define what is and is not included |
| Estimate | Approximate effort, cost, complexity or duration |
| Allocate | Assign resources or responsibilities |
| Stage | Divide implementation into phases |
| Roadmap | Describe longer-term development stages |
| Checkpoint | Define moments for review |
| Gate | Require conditions to be met before proceeding |
| Rollback | Define how to reverse a failed change |

A plan earns its keep when it includes dependencies, checkpoints and rollback conditions — without
those, it's a tidy list of intentions rather than a plan.

## 19. Output modifiers

Not primary task verbs — these shape the character of the response.

| Modifier | Effect |
|---|---|
| Concise | Fewer words, still complete |
| Comprehensive | Cover the full relevant scope |
| Structured | Clear hierarchy and sections |
| Actionable | Steps that can be carried out |
| Specific | Avoid vague statements |
| Concrete | Use defined details and examples |
| Evidence-based | Ground conclusions in reliable support |
| Source-bound | Use only supplied sources |
| Critical | Examine weaknesses rather than accepting claims |
| Neutral | Avoid persuasive or emotional framing |
| Technical | Precise specialist language |
| Beginner-friendly | Explain terms, avoid assumed expertise |
| Implementation-ready | Enough detail to begin building |
| Machine-readable | Formats such as JSON, YAML or CSV |
| Human-readable | Optimise for clarity and navigation |
| Deterministic | Reduce unnecessary variation |
| Minimal-change | Preserve existing material wherever possible |
| Adversarial | Search actively for flaws |
| Chronological | Arrange by time |
| Thematic | Arrange by subject |

Modifiers shouldn't contradict each other. "Comprehensive and extremely brief" can work for a
narrow topic; for a large one it usually produces compressed mush.

## 20. Weak or ambiguous instructions

The catch-all verbs this whole skill exists to replace: *ingest*, *process*, *understand*,
*improve*, *optimise*, *fix*, *continue*, *expand*, *research*. Each says almost nothing about the
intended transformation on its own, — the upgrade table in `SKILL.md` step 2 covers what each one
is usually standing in for and which direction to push it,.

---

## Compound prompt patterns

The strongest prompts combine several categories in a deliberate order. A few worked shapes:

- **Research** — locate authoritative sources, extract the relevant evidence, compare competing
  claims, synthesise the findings, cite each substantive conclusion.
- **Document review** — review the document, identify contradictions and omissions, classify
  issues by severity, propose corrections,, validate the revised version.
- **Integration** — analyse the new material, compare it with the existing system, consolidate
  overlaps, reconcile contradictions, integrate only the relevant changes.
- **Coding** — inspect the code, reproduce the fault, identify the root cause, implement the
  smallest safe fix, test affected behaviour, report any remaining risk.
- **Design** — extract requirements, identify constraints and dependencies, propose several
  approaches, evaluate trade-offs, develop the strongest option into an implementation-ready
  design.
- **Writing** — analyse the original meaning and tone, restructure weak passages, remove
  repetition, clarify ambiguous wording, preserve all factual content.
- **Audit** — audit the complete system for inconsistencies, broken dependencies, stale
  references and missing requirements; correct each issue; repeat the audit.

## Prompt formula

**[Action]** the **[material]** to achieve **[goal]**, using **[criteria]**. Preserve
**[constraints]**, exclude **[unwanted material]**, output as **[format]**, then
**[validation step]**.

Example: "Analyse the supplied technical notes to produce an implementation-ready specification,
using reliability and maintainability as the main criteria. Preserve all verified requirements,
exclude speculative features, output as structured Markdown, then validate every section against
the source material."
