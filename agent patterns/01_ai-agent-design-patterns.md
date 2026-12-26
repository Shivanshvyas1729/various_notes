# AI Agent System Design Patterns

Ye notes "2,000+ Hours of Building AI Agents in 22 Minutes" video se banaye gaye hain. Language Hinglish rakhi hai, technical terms English mein. Icons aur diagrams samajhne mein madad ke liye hain.

---
<details><summary>short notes </summary>
AI Agent System Design Patterns — Complete Short Notes
Combined from your original notes and the additional engineering concepts. The explanations are concise but retain the important technical details.
1. Agency vs Control Tradeoff
Agency: How much freedom an AI agent has to make decisions and execute actions.

Control: How much the developer or human controls the agent's decisions and actions.
Level	Description	Example
Low agency	Code defines steps	Fixed business workflow
Balanced	Model decides within defined boundaries	Research agent with tool permissions
High agency	Model dynamically decides actions	Autonomous coding agent
Principle: Give an agent only as much autonomy as the task requires. Higher-risk actions need stronger controls.
2. Three Categories of AI Systems
Category	Who decides the steps?	Agency
Workflows	Developer/code	Low
Autonomous Agents	Model	Higher
Multi-Agent Systems	Multiple coordinated agents	Depends on architecture and permissions
Part 1: Workflows (4 Patterns)
Workflows use predefined steps and control flow. The developer defines the process, and LLMs perform specific tasks within it.
1. Prompt Chaining
Definition: Break a large task into smaller sequential LLM calls. Each stage's output becomes the next stage's input.

Flow:
Input → LLM 1 → LLM 2 → LLM 3 → Final Output


Example: Sales proposal generation.
1. Extract requirements.
2. Match requirements with available products.
3. Generate the proposal.
4. Validate the output.
Important engineering concepts:
- Stage separation: Each LLM call has one responsibility.
- Input/output contracts: Define what each stage receives and returns.
- Structured output: Use JSON or schemas where appropriate.
- Validation: Verify outputs before passing them forward.
- Error handling: Identify which stage failed.
Advantages: Easy debugging, testing, and tracking.

Limitation: Works best when the sequence of steps is predictable.
2. Routing
Definition: Classify an incoming request and send it to the appropriate processing path.

Flow:
Request → Classifier → Router
                       ├── Billing
                       ├── Shipping
                       ├── Returns
                       └── Human Support


Example: Customer support system.
- Payment issue → Billing agent.
- Delivery issue → Shipping agent.
- Return request → Returns agent.
Important engineering concepts:
- Classification accuracy: Correctly identify request categories.
- Confidence threshold: Identify uncertain classifications.
- Fallback handling: Route unclear requests to humans.
- Route-specific processing: Each path has its own instructions and tools.
- Routing validation: Check whether the selected path is appropriate.
Advantage: Avoids running unnecessary processing steps.

Limitation: Depends on correct classification and predefined routes.
3. Parallelization
Definition: Execute independent tasks simultaneously and combine their results.

Flow:
             ┌── Financial Review ──┐
Document ────┼── Legal Review ──────┼── Aggregation → Output
             └── Compliance Review ┘


Example: Contract review.
- Financial agent checks financial terms.
- Legal agent checks obligations.
- Compliance agent checks regulatory requirements.
All three work simultaneously.

Important engineering concepts:
Concept	Meaning
Task independence	Tasks should not depend on each other's outputs
Concurrency limit	Control the number of simultaneous executions
Timeout management	Set maximum execution time
Partial failure	Handle situations where some workers fail
Result aggregation	Combine results from all workers
Deterministic aggregation	Apply consistent rules to combine outputs
Advantages: Reduces latency and improves execution efficiency.

Limitation: More complicated execution and aggregation.

Rule: If task B requires task A's output, execute them sequentially rather than in parallel.
4. Evaluator-Optimizer
Definition: One LLM generates an output, while another evaluates it. If the output fails, feedback is sent back for revision.

Flow:
Generator → Evaluator → Pass? 
                ↑          ├── Yes → Final Output
                │          └── No → Feedback
                └──────── Revision


Example: Marketing content generation.
1. Generator creates ad copy.
2. Evaluator checks brand compliance and accuracy.
3. Feedback identifies problems.
4. Generator revises the output.
Important engineering concepts:
- Evaluation criteria: Define measurable quality requirements.
- Rubric-based evaluation: Check accuracy, completeness, relevance, and compliance separately.
- Feedback specificity: Explain exactly what failed.
- Independent evaluation: Avoid relying only on the generator's judgment.
- Retry limits: Set a maximum number of attempts.
- Human escalation: Escalate repeated failures.
Advantage: Improves output quality through iterative feedback.

Limitation: Additional LLM calls increase cost and latency.
Part 2: Autonomous Agents (2 Patterns)
Autonomous agents dynamically decide what action to take based on the task and observations.

Unlike workflows, their next steps are not necessarily predefined.
5. ReAct (Reason + Act)
Definition: The agent reasons about the current situation, executes an action, observes the result, and decides what to do next.

Flow:
Goal → Reason → Act → Observe → Reason → Act


Example: Production incident investigation.
1. Agent checks application logs.
2. Finds an unusual error.
3. Checks recent deployments.
4. Observes a correlation.
5. Investigates the likely root cause.
Important engineering concepts:
- Tool permissions: Define which tools the agent can access.
- Maximum iterations: Limit reasoning and action cycles.
- Stop conditions: Define when execution should finish.
- Tool failure handling: Handle failed API calls and invalid responses.
- Observation validation: Verify returned information.
- Human approval: Require approval for high-impact actions.
Advantage: Useful for dynamic investigation and tasks where each result changes the next action.

Limitation: Can lose track of the overall objective during long executions.
6. Plan and Execute
Definition: The agent first creates a plan, then executes individual steps and updates the plan when necessary.

Flow:
Goal → Planning → Execution → Progress Check
          ↑                         |
          └──── Replanning ─────────┘


Example: Building a complete software application.
1. Analyze requirements.
2. Create implementation tasks.
3. Execute tasks.
4. Track progress.
5. Update the plan if requirements or conditions change.
6. Verify completion.
Important engineering concepts:
- Task prioritization: Identify which tasks should be performed first.
- Dependency tracking: Identify prerequisite tasks.
- Progress tracking: Maintain completed, pending, and failed tasks.
- Dynamic replanning: Update the plan when circumstances change.
- Completion verification: Check whether the original objective was achieved.
- Failure recovery: Retry or redesign failed steps.
Advantage: Better for long-running and complex tasks.

Limitation: Initial plans may become outdated when new information appears.

Combination: Plan and Execute can use ReAct to execute each individual step.
Part 3: Multi-Agent Systems (2 Patterns)
Multi-agent systems use multiple specialized agents that coordinate toward a shared objective.

Important rule: Start with a single agent. Use multi-agent architecture when evaluations or operational requirements demonstrate that a single agent is insufficient.
7. Hierarchical Architecture (Supervisor + Sub-agents)
Important architecture
Definition: A supervisor agent breaks down a large task, delegates subtasks to specialized agents, and combines their results.

Architecture:
                 User
                   |
             Supervisor
              /   |   \
             /    |    \
          Agent  Agent  Agent
          A      B      C
           \     |     /
            \    |    /
             Findings
                 |
             Supervisor
                 |
            Final Output


Example: Software development system.
- Research agent investigates requirements.
- Coding agent implements changes.
- Review agent examines the code.
- Supervisor coordinates and combines results.
Why hierarchical architecture is useful
1. Context Isolation

Each sub-agent maintains its own task-specific context. The supervisor does not need every intermediate detail.

2. Knowledge Preservation

Specialized agents retain relevant findings in their working context. Structured handoffs help prevent information loss.

3. Parallelization

Independent subtasks can execute simultaneously.

4. Separation of Responsibilities

Supervisor handles orchestration; sub-agents handle specialized execution.
Supervisor responsibilities
Responsibility	Meaning
Task decomposition	Break a large task into smaller subtasks
Task assignment	Assign work according to agent specialization
Dependency management	Identify sequential and parallel tasks
Result validation	Verify returned results
Conflict resolution	Resolve contradictory findings
Final synthesis	Combine findings into a coherent output
Failure recovery	Retry, reassign, or escalate failed tasks
Important limitation: Hierarchical architecture does not automatically preserve all knowledge. The supervisor must receive sufficiently detailed and structured findings from workers.
8. Peer-to-Peer Architecture
Definition: Multiple agents communicate directly without a central supervisor.

Architecture:
       Demand Agent
          ↕     ↖
          ↕      ↘
Competition ↔ Regulations
   Agent          Agent
          |
      Final Opinion


Example: Market research.
- Demand agent investigates market demand.
- Competition agent investigates competitors.
- Regulations agent investigates legal requirements.
- Agents exchange findings and influence each other's investigations.
Important engineering concepts:
- Direct communication: Agents exchange findings.
- Shared objective: All agents work toward the same outcome.
- Independent perspectives: Each agent has its own specialization.
- Conflict resolution: Contradictory findings must be reconciled.
- Communication overhead: More interactions increase complexity.
- Coordination rules: Define how the final decision is reached.
Advantage: Useful for exploratory tasks requiring diverse perspectives.

Limitation: Harder to coordinate, debug, and control. Communication costs can grow significantly.
3. Multiple Agents vs Multi-Agent System
Point	Multiple Agents	Multi-Agent System
Purpose	Separate, unrelated tasks	Shared objective
Coordination	Not necessary	Required
Communication	May be independent	Agents exchange information
Example	Email agent, invoice agent	Research agent + coding agent
</details>
## Table of Contents

- [Icons ki Legend](#icons-ki-legend)
- [Agency vs Control Tradeoff](#agency-vs-control-tradeoff)
- [Teen Categories](#teen-categories)
- [Part 1: Workflows (4 Patterns)](#part-1-workflows-4-patterns)
- [Part 2: Autonomous Agents (2 Patterns)](#part-2-autonomous-agents-2-patterns)
- [Part 3: Multi-Agent Systems (2 Patterns)](#part-3-multi-agent-systems-2-patterns)
- [Multiple Agents vs Multi-Agent System](#multiple-agents-vs-multi-agent-system)
- [Kab Kaunsa Pattern Chunein](#kab-kaunsa-pattern-chunein)
- [Interview Mein Kya Bolna Hai](#interview-mein-kya-bolna-hai)
- [Recap](#recap)

---

## Icons ki Legend

| Icon | Matlab |
|---|---|
| 👤 | Human (user ya reviewer) |
| 🤖 | LLM ya AI model call |
| 🧠 | Agent ka reasoning (sochna) |
| 🛠️ | Tool call (search, database, API) |
| 💻 | Code jo flow control karta hai |
| 🔀 | Routing ya branching |
| ⚡ | Parallel execution |
| ✅ | Evaluator ya check (pass) |
| ❌ | Fail, revision chahiye |
| 📋 | Plan ya to-do list |
| 🎯 | Final goal ya output |
| 🧑‍✈️ | Supervisor ya orchestrator agent |
| 👷 | Sub-agent (worker) |
| 🗂️ | Context ya memory |

---

## Agency vs Control Tradeoff

Ye video ka sabse important framework hai. Jab bhi AI system design karte ho, poochho: AI ko kitna agency (faisla lene ki power) doon, aur human ka control kitna rakhun?

Example 1: Customer support agent jo bina approval ke refund de sakta hai. Agar wo galat refund karne laga toh company ka paisa jaata hai.

Example 2: Health insurance claim process karne wala agent. Agar wo bina human check ke claim approve ya reject kare, toh logon ka nuksaan ho sakta hai.

Goal zyadatar companies ka "sabse autonomous agent" banana nahi hai. Goal hai: utni autonomy jitni kaam ke liye zaroori hai, aur stakes ke hisaab se control.

```mermaid
flowchart LR
    LO["🔒 Low Agency<br/>Full control<br/>(code decide karta hai)"] --> MID["⚖️ Balance<br/>Stakes ke hisaab se"]
    MID --> HI["🚀 High Agency<br/>Full autonomy<br/>(model decide karta hai)"]
    LO -.- W["Workflows"]
    MID -.- A["Autonomous Agents"]
    HI -.- M["Multi-Agent Systems"]
```

---

## Teen Categories

| Category | Kaun steps define karta hai? | Agency | Patterns |
|---|---|---|---|
| 🔧 Workflows | Developer (code mein) | Kam | 4 |
| 🤖 Autonomous Agents | Model khud | Zyada | 2 |
| 👥 Multi-Agent Systems | Multiple agents coordinate karte hain | Sabse zyada | 2 |

```mermaid
flowchart TD
    AI["AI Systems"] --> WF["🔧 Workflows<br/>(code decides steps)"]
    AI --> AG["🤖 Autonomous Agents<br/>(model decides next action)"]
    AI --> MA["👥 Multi-Agent Systems<br/>(agents share one goal)"]
    WF --> P1["Prompt Chaining"]
    WF --> P2["Routing"]
    WF --> P3["Parallelization"]
    WF --> P4["Evaluator-Optimizer"]
    AG --> P5["ReAct"]
    AG --> P6["Plan and Execute"]
    MA --> P7["Hierarchical"]
    MA --> P8["Peer-to-Peer"]
```

---

## Part 1: Workflows (4 Patterns)

Workflows mein developer orchestration control karta hai. Steps aur branches pehle se code mein define hote hain, aur LLM sirf kuch points pe use hota hai (jaise classify karna, information nikalna, ya kuch generate karna).

Kab use karein: Jab process achhi tarah samajh aata ho aur steps pehle se map kiye ja sakte hon. Zyadatar business processes mein approvals aur rules pehle se hote hain.

Faayda: Har step ko alag se test kar sakte ho, aur failure exact step pe pata chal jaata hai.

Companies mein business processes, rules aur approvals pehle se hote hain. Isliye workflow unke liye natural fit hai.

![Companies ke business processes, rules aur approvals](17-companies-processes-rules-approvals.png)

Workflow mein har step aur decision ka record rehta hai, jisse pata chalta hai kaunse steps chale, kya decision liya gaya, aur kahan galti hui.

![Steps, decision aur error ka record](18-audit-steps-decision.png)

Audit aur compliance ke liye ye bahut kaam aata hai, kyunki AI ke action ko explain karna padta hai.

![Audit aur compliance ke liye action explain karna](19-audit-explain-compliance.png)

![Workflow ka basic flow](06-same-steps-problem.png)

### 1. Prompt Chaining 🔗

Ek bada kaam chhote stages mein todte hain. Ek LLM call ka output agle call ka input bantaa hai.

![Output se input chaining](01-chaining-output-to-input.png)

Har stage ka apna prompt aur apna job hota hai.

![Har stage ka alag prompt aur job](02-chaining-prompts-and-jobs.png)

Stages ke beech mein check bhi lagaya ja sakta hai, jo code mein define hota hai.

![Stages ke beech checks](03-chaining-with-checks.png)

Example: Sales proposal banana.

```mermaid
flowchart LR
    IN["📄 Discovery notes"] --> S1["🤖 Step 1<br/>Requirements nikalo"]
    S1 --> C1{"✅ Check"}
    C1 --> S2["🤖 Step 2<br/>Approved offerings se match"]
    S2 --> S3["🤖 Step 3<br/>Proposal draft karo"]
    S3 --> OUT["🎯 Proposal"]
```

![Proposal ke steps](04-proposal-steps.png)

Faayda: Agar proposal galat hai, toh dekh sakte ho ki problem extraction mein thi, matching mein, ya drafting mein.

![Problem kaunse step mein tha](05-proposal-failure-points.png)

Real-world example: Ek chhoti online shop ko har product ki listing banani hai. Step 1 mein supplier ki sheet se features nikalte hain. Step 2 mein unhe customer-friendly description mein likhte hain. Step 3 mein SEO keywords check karte hain. Agar listing mein kuch ajeeb lage, toh pata chal jaata hai ki gadbad kis step mein hui.

Limit: Ye assume karta hai ki har request same steps se jaayegi.

### 2. Routing 🔀

Jab har request same steps se nahi jaana chahiye, tab routing kaam aata hai. Upar wale image mein dikh raha hai ki sab requests ek hi steps se guzarti hain, jo har case ke liye sahi nahi hota.

![Alag requests ke liye alag handling](07-routing-separate-handling.png)

Routing mein AI sirf category decide karta hai, aur code decide karta hai ki kaunsa path chalega.

```mermaid
flowchart TD
    REQ["📩 Customer request"] --> CL["🤖 Classify karo"]
    CL -->|billing| B["💳 Billing process"]
    CL -->|shipping| S["📦 Shipping process"]
    CL -->|returns| R["↩️ Returns process"]
    CL -->|samajh nahi aaya| H["👤 Human ko bhejo"]
```

![Routing with code aur review path](08-routing-with-review-path.png)

Uncertain classification ke liye fallback zaroori hai, jaise human escalation.

Customer support example:

![Customer support routing](09-routing-customer-support.png)

"Mujhe do baar charge hua" billing mein jaata hai, "mera package kahan hai" shipping mein, aur "mujhe shoes return karne hain" returns mein.

Har route ka apna response time aur process ho sakta hai.

![Har route ka response time](10-routing-response-time.png)

Real-world example: Ek bank ki helpline. Jab customer bolta hai "mera card block karo", toh call card team ke paas jaati hai. "Loan ke baare mein poochna hai" loan team ke paas. Agar AI ko samajh na aaye, toh call ek insaan agent ko jaati hai. Customer ko kam wait karna padta hai, aur galat team ke paas call jaane ki chance bhi kam hoti hai.

### 3. Parallelization ⚡

Jab kaam ek doosre pe depend nahi karte, toh unhe ek saath chalaya jaata hai. Response time kam hota hai.

Rule: Agar ek call ko doosre call ka output chahiye, toh wo sequential hi chalega.

![Ek task, kai jobs, ek final aggregate](11-parallelization-aggregate.png)

Example: Contract review. Teen alag checks ek saath chalte hain, aur final review mein sab results aate hain.

![Contract review parallel mein](12-parallelization-contract-review.png)

```mermaid
flowchart TD
    DOC["📑 Contract"] --> SPLIT["⚡ Parallel"]
    SPLIT --> F["🤖 Financial terms"]
    SPLIT --> L["🤖 Legal obligations"]
    SPLIT --> C["🤖 Compliance issues"]
    F --> AGG["🤖 Final review<br/>(sab results ka wait)"]
    L --> AGG
    C --> AGG
    AGG --> OUT["🎯 Final report"]
```

Trade-off: Execution step complicated hota hai, lekin latency kam hoti hai.

#### Parallelization Ke Engineering Considerations

- **Concurrency limit:** Unlimited LLM calls ek saath mat chalao. Rate limits aur cost dono control mein rakho.
- **Timeout management:** Har parallel task kitni der tak chal sakta hai, ye pehle se define karo.
- **Partial failure handling:** Agar ek worker fail ho jaaye aur baaki succeed ho jaayein, toh kya karna hai, ye decide karo.
- **Result aggregation:** Alag workers ke outputs ko kaise combine karna hai, ye define karo.
- **Deterministic aggregation:** Results ko combine karne ke liye consistent rules use karo, poori tarah se ek aur LLM call par depend mat raho.

Real-world example: Ek travel planner app. Flight prices, hotel options aur local weather ek saath check hote hain. Sab aane ke baad ek achha sa itinerary banta hai. User ko ek ek karke wait nahi karna padta.

### 4. Evaluator-Optimizer Loop 🔁

Ek LLM output banata hai, dusra evaluate karta hai. Fail hone par revision hota hai. Loop code mein define hota hai, jisme pass ka criteria aur retries ki limit bhi hoti hai.

![Generate, evaluate, revise](13-evaluator-optimizer.png)

Chaining se alag ye isliye hai ki yahan loop back-and-forth chalta hai jab tak output pass na ho.

```mermaid
flowchart LR
    G["🤖 Generator<br/>draft banao"] --> E{"✅ Evaluator<br/>pass?"}
    E -->|Pass| OUT["🎯 Final output"]
    E -->|Fail ❌| FB["📝 Feedback"]
    FB --> G
    E -->|Same problem baar baar| H["👤 Human ko bulao"]
```

Important: Retries cap karo taaki loop kabhi khatam na ho. Agar evaluator baar baar same problem pakde, toh human ko involve karo.

#### Evaluator-Optimizer Ki Evaluation Quality

- **Evaluation criteria:** Output generate karne se pehle measurable quality standards define karo.
- **Rubric-based evaluation:** Correctness, completeness, relevance aur compliance ko alag-alag check karo, sab ko ek score mein mat milao.
- **Feedback specificity:** Evaluator ko bataana chahiye ki exactly kya fail hua aur kyun. "Acha nahi hai" kaafi nahi hai.
- **Retry limits:** Maximum retries set karo taaki infinite loop na bane.
- **Escalation:** Baar-baar fail hone wale output ko human ke paas bhejo.
- **Independent evaluation:** Sirf generator ke apne judgment par depend mat raho. Alag evaluator ya deterministic check rakho.

![Retry cap aur human involvement](14-evaluator-retry-cap.png)

Real-world example: Ek marketing team ka ad copy. Writer pehla draft likhta hai. Brand checker dekhta hai ki tone sahi hai ya nahi, aur koi galat claim toh nahi. Fail hone par writer revise karta hai. Teen baar mein bhi baat na bane, toh ek human reviewer ko file bheji jaati hai.

### Workflows Ko Combine Kar Sakte Ho

Ye patterns building blocks hain. Ek real system mein inhe saath mein bhi use kar sakte ho: router se path chuno, kuch checks parallel chalao, aur evaluator se output check karo, phir hi wo bahar jaaye.

![Router, parallel checks aur evaluator ka combination](16-combined-workflow.png)

### Workflow Ka Ek Example Test

Job applications screen karne ka system: resume, cover letter aur portfolio review karo, phir ek recommendation do.

![Job application screening](15-parallel-job-screening.png)

Hint: teeno reviews ek doosre pe depend nahi karte, toh unhe parallel chala sakte ho. Sirf final recommendation ko teeno results chahiye.

---

## Pattern Reject Karke Dusra Kaise Chunein

Pehle workflow se shuru karo. Har step pe ek sawaal poocho. Agar jawab "haan" hai toh us pattern ko chhod kar agle ko chuno.

| Step | Sawaal | Agar "nahi" | Agar "haan" |
|---|---|---|---|
| 1 | Kya saare steps pehle se map ho sakte hain? | Workflow reject karo | Workflow chuno (chaining, routing, parallel, evaluator) |
| 2 | Kya next step result pe depend karta hai? | Autonomous agent reject karo | Autonomous agent chuno (ReAct ya plan and execute) |
| 3 | Kya single agent evals mein fail hota hai? | Multi-agent reject karo | Multi-agent chuno (hierarchical ya peer-to-peer) |

Example: Customer refund process. Rules fixed hain, toh Step 1 mein "haan" aata hai, aur workflow chuno. Agar agent ko khud investigate karna pade (jaise payment logs dekhna), toh Step 2 mein "haan", aur ReAct chuno.

```mermaid
flowchart TD
    S1{"Steps pehle se map ho sakte hain?"} -->|Haan| WF["🔧 Workflow chuno"]
    S1 -->|Nahi, reject| S2{"Next step result pe depend karta hai?"}
    S2 -->|Haan| AG["🤖 Autonomous agent chuno"]
    S2 -->|Nahi, reject| S3{"Single agent fail hota hai?"}
    S3 -->|Haan| MA["👥 Multi-agent chuno"]
    S3 -->|Nahi, reject| ST["Single agent ya workflow hi kaafi hai"]
```

Rule: Simple pattern hamesha pehle try karo. Complex pattern tabhi lo jab simple wale ka fail hona evals ya real results se prove ho jaaye.

---

## Part 2: Autonomous Agents (2 Patterns)

Yahan model khud decide karta hai ki kaunsi action lena hai, kaunse tool call karne hain, aur kab rukna hai. Steps pehle se fix nahi hote.

![Do runs, similar outcome](20-agent-runs-similar-outcome.png)

Agent loop: Action lo, result dekho, result context mein daalo, phir agla step decide karo. Ye tab tak chalta hai jab task complete ho ya stopping criteria mil jaaye.

```mermaid
flowchart TD
    START["🎯 Goal"] --> THINK["🧠 Model sochta hai"]
    THINK --> ACT["🛠️ Tool call"]
    ACT --> OBS["👀 Result dekho"]
    OBS --> CTX["🗂️ Context mein add karo"]
    CTX --> DONE{"✅ Complete?"}
    DONE -->|Nahi| THINK
    DONE -->|Haan| END["🎯 Output"]
    HUMAN["👤 Permissions aur<br/>stopping rules tum define karte ho"] -.-> THINK
```

Lambe tasks mein purane context ko summarize karna padta hai, taaki context bharta na jaaye. LangGraph aur OpenAI Agent SDK jaise frameworks ye loop provide karte hain.

![Agent loop with working context](21-agent-loop-working-context.png)
![Framework: tum define karte ho, framework chalata hai](22-framework-you-define-vs-framework.png)
![Permissions aur stopping criteria tum decide karte ho](23-you-decide-permissions-stopping.png)

![ReAct vs Plan and Execute](24-react-vs-plan-and-execute.png)

### 5. ReAct (Reason + Act) 🧠🛠️

Model pehle reasoning likhta hai, phir action leta hai (tool call ya retrieval), phir repeat karta hai. Ye approach 2022 ke ek research paper se aayi hai, jo Princeton aur Google ne publish kiya tha.

![ReAct loop: reason, act, repeat](25-react-reason-act-loop.png)

Example: Production incident investigate karna. Agent logs check karta hai, ek unusual error dikhta hai, recent deployments dekhta hai, aur next clue follow karta hai. Pehle se poora investigation plan nahi chahiye.

![ReAct production incident example](26-react-production-incident.png)

```mermaid
flowchart LR
    T1["🧠 Thought:<br/>logs check karoon"] --> A1["🛠️ Action:<br/>logs dekho"]
    A1 --> O1["👀 Observation:<br/>unusual error"]
    O1 --> T2["🧠 Thought:<br/>recent deploy dekhoon"]
    T2 --> A2["🛠️ Action:<br/>deployments dekho"]
    A2 --> O2["👀 Observation:<br/>deploy ke baad error"]
    O2 --> T3["🧠 Thought:<br/>root cause mil gaya"]
```

Limit: Lambe tasks mein sirf last result pe react karne wala agent track kho sakta hai ki kya complete karna hai.

#### ReAct Ke Stopping Aur Execution Controls

- **Maximum iteration limits:** Loop kabhi infinite na chale, isliye step count ki limit rakho.
- **Tool execution permissions:** Agent kaun se tools use kar sakta hai aur kis scope mein, ye define karo.
- **Tool failure handling:** Tool fail hone par kya karna hai (retry, alternate tool, ya rukna).
- **Observation validation:** Tool ka result sahi hai ya nahi, ye check karo, phir agle step mein use karo.
- **Stop conditions:** Clear conditions define karo jab agent ruk jaaye.
- **Human approval for high-impact actions:** Refund, payment ya data delete jaise kaam bina human approval ke mat karne do.

### 6. Plan and Execute 📋

Agent pehle poora plan banata hai, phir steps execute karta hai, aur zaroorat padne par plan update karta hai.

Insaan ki tarah socho: chhota kaam hota hai toh action lo aur dekho. Lamba kaam (jaise poore din ka plan) ho toh pehle to-do list banate ho. Claude Code ya Codex jaise coding agents bhi bade task ke liye to-do list banate hain phir execute karte hain.

![Plan ke steps ka status](27-plan-steps-status.png)

```mermaid
flowchart TD
    G["🎯 Bada task"] --> P["📋 Plan banao"]
    P --> S1["✅ Step 1 (done)"]
    S1 --> S2["🛠️ Step 2 (chal raha)"]
    S2 --> S3["⬜ Step 3 (pending)"]
    S2 -.->|zaroorat pe| UP["📋 Plan update"]
    UP -.-> S3
```

Ye dono patterns saath bhi chal sakte hain: plan banao, aur har step ko ReAct se execute karo.

#### Plan and Execute Ka Plan Management

- **Task prioritization:** Kaunsa step pehle hona chahiye, ye plan mein clear ho.
- **Dependency tracking:** Har step kis step pe depend karta hai, ye track karo.
- **Progress tracking:** Kaunse steps complete hue, kaunsa chal raha hai, aur kaunsa pending hai, ye dikhna chahiye.
- **Dynamic replanning:** Naya information mile toh plan ko update karo, purane plan par chipke mat raho.
- **Completion verification:** Har step ke baad check karo ki wo sach mein complete hua hai.
- **Recovery from failed steps:** Step fail hone par retry, skip ya replan karne ka tarika pehle se socho.

![Plan and execute, same loop mein ReAct](28-plan-execute-with-react.png)

---

## Part 3: Multi-Agent Systems (2 Patterns)

Multi-agent system mein kai agents ek shared outcome ke liye coordinate karte hain.

![Multiple agents, har ek apne tools ke saath](30-multiple-agents-separate-tools.png)
![Multi-agent system: shared outcome](31-multiagent-shared-outcome.png)

Sabse important rule: Multi-agent tabhi use karo jab single agent empirically (evals se) ya operationally fail ho. Ye zyada cost, coordination aur debugging laata hai.

![Multi-agent ki complexity aur cost](46-peer-complexity-cost.png)

![Multi-agent kab useful hai: specialized agents, separate context, independent work](34-when-multiagent-specialized-context.png)

### Single Agent Kab Fail Hota Hai

Multi-agent tab lo jab single agent sach mein kaam nahi kar pa raha ho. Ye do tarah se pata chalta hai:

- **Empirically (evals se):** Testing aur evaluations dikhate hain ki single agent kaam nahi kar sakta.
- **Operationally (practice se):** Real run mein dikhta hai ki kaam ko parallel chalana hai, ya alag-alag context manage karna hai.

Dono mein se koi bhi reason na ho, toh multi-agent mat lo. Ye extra complexity aur coordination ka cost laata hai.

![Single agent: empirically ya operationally fail](35-single-agent-fails-empirically-operationally.png)


### 7. Hierarchical (Supervisor + Sub-agents) 🧑‍✈️👷

Ek supervisor agent task ko todta hai, sub-agents ko kaam deta hai, aur results ko combine karta hai. Har sub-agent ke paas apne instructions, tools aur context hote hain.

![Supervisor bada task todta hai](32-supervisor-larger-task.png)

Ye manager aur reports jaisa hai. Reports apna kaam karke result manager ko dete hain.

![Supervisor aur sub-agents](36-supervisor-subagents.png)
![Main agent aur subagent ke parts](37-main-agent-subagent-driver.png)

Main reasons: Main agent ka context saaf rehta hai, aur parallel work ka faayda milta hai. Research aur search type ke kaam mein ye bahut useful hai.

#### Hierarchical Architecture Kyun Useful Hai

Ye architecture bade aur complex tasks ke liye useful hai, kyunki ye teen challenges handle karta hai:

- **Clean supervisor context:** Supervisor har intermediate detail, tool result, log aur observation apne paas nahi rakhta. Wo orchestration aur final decision par focus karta hai.
- **Knowledge preservation:** Har sub-agent apna task-specific context, instructions aur findings rakhta hai. Isse supervisor ka context bhaari hone par ya summarize karne par important detail kho nahi jaati. Sub-agents ko structured aur detailed findings return karne chahiye.
- **Parallelization:** Independent subtasks ek saath chal sakte hain, jisse execution time kam hota hai.

Ek zaroori baat: Hierarchical architecture apne aap knowledge preservation ki guarantee nahi deta. Supervisor ko sub-agents se kaafi detailed aur structured findings milne chahiye, warna aggregation ke time important information kho sakti hai.

> **Core principle:** Supervisor ka context overall objective, task delegation, coordination aur final decision par focused rakho. Sub-agents detailed, specialized knowledge aur execution sambhalein. Isse orchestration aur execution alag rehte hain.

Supervisor ko ye pata hona chahiye ki kya karna hai, har sub-agent ne kya discover kiya, aur findings final objective mein kaise fit hoti hain. Use har detail pata hona zaroori nahi hai ki sub-agent ne kaam kaise kiya.

#### Supervisor Ki Responsibilities

- **Task decomposition:** Bade task ko chhote, independently executable subtasks mein todna.
- **Task assignment:** Har sub-agent ki specialization aur capability ke hisaab se kaam dena.
- **Dependency management:** Pehchaanna kaunse tasks parallel chal sakte hain aur kaunse sequential chahiye.
- **Result validation:** Check karna ki sub-agent ka output original task ki requirements poori karta hai ya nahi.
- **Conflict resolution:** Alag sub-agents ke contradictory findings ko resolve karna.
- **Final synthesis:** Findings ko combine karna, bina important evidence aur assumptions kho ke.
- **Failure recovery:** Sub-agent fail ho toh retry, reassign ya escalate karna.

![Clean context aur parallelization](38-clean-context-parallelization.png)

```mermaid
flowchart TD
    USER["👤 User"] --> SUP["🧑‍✈️ Supervisor Agent"]
    SUP -->|kaam do| W1["👷 Sub-agent 1<br/>codebase research"]
    SUP -->|kaam do| W2["👷 Sub-agent 2<br/>bug investigate"]
    SUP -->|kaam do| W3["👷 Sub-agent 3<br/>code review"]
    W1 -->|findings| SUP
    W2 -->|findings| SUP
    W3 -->|findings| SUP
    SUP --> OUT["🎯 Final answer"]
```

### 8. Peer-to-Peer 👥

![Peer-to-peer kab useful hai](40-peer-when-feedback-exploratory-backgrounds.png)
![Global company ke alag agents](41-peer-global-company-agents.png)
![Har agent ka apna opinion, final opinion](42-peer-final-opinion.png)

Koi supervisor nahi hota. Sab agents flat hote hain aur ek doosre se directly baat karte hain. Har agent apna feedback aur results share karta hai.

Ye bahut kam production mein use hota hai, kyunki complexity aur cost bahut badh jaati hai.

![Single agent par bahut context bhari padti hai](43-peer-single-agent-overloaded-context.png)
![Single agent mein sab average ho jaata hai](44-peer-single-agent-averaged-out.png)

![Peer-to-peer agents results aur feedback share karte hue](39-peer-to-peer-results-feedback.png)

Kab useful hai: Exploratory task jisme alag-alag perspectives chahiye. Example: Ek global company jo nayi markets research kar rahi hai. Demand agent, competition agent aur regulations agent alag data dekhte hain, aur debate karke final opinion banate hain.

```mermaid
flowchart TD
    D["📊 Demand Agent"] <-->|findings share| C["🏢 Competition Agent"]
    C <-->|findings share| R["⚖️ Regulations Agent"]
    R <-->|findings share| D
    D -.-> M["🎯 Market opinion<br/>(debate ke baad)"]
    C -.-> M
    R -.-> M
```

Dhyan dene wali baat: Is pattern mein koi ek supervisor nahi hai, toh har agent ki findings doosre ke next investigation ko influence karti hain.

![Koi single supervisor nahi, agents ek doosre ko findings dete hain](45-peer-agents-findings-no-supervisor.png)

### Multi-Agent Mein Ek Practical Baat

Coding agents jaise Claude Code aur Codex peer-to-peer use nahi karte. Wo scoped sub-agents use karte hain, kyunki hierarchical delegation trace karna aur samajhna easy hota hai.

![Coding agents mein hierarchical delegation](50-hierarchical-coding-agents.png)

![Research aur implement agents findings share karte hue](33-research-implement-findings.png)

---

## Multiple Agents vs Multi-Agent System

![Multiple agents aur multi-agent system ka difference](29-multiple-agents-vs-multiagent-system.png)

Ye dono ek jaise lagte hain, lekin alag hain.

| Point | Multiple Agents | Multi-Agent System |
|---|---|---|
| Kaam | Alag-alag, unrelated | Ek shared outcome ke liye |
| Coordination | Nahi | Haan |
| Example | 5 agents jo 5 alag kaam karte hain | Ek agent research kare, doosra code change kare |
| Complexity | Seedhi | Bahut zyada |

```mermaid
flowchart LR
    subgraph MULTI["🤖🤖🤖 Multiple Agents (unrelated)"]
        A1["Agent A<br/>email reply"]
        A2["Agent B<br/>invoice check"]
        A3["Agent C<br/>report banao"]
    end
    subgraph MAS["👥 Multi-Agent System (shared goal)"]
        B1["🔍 Research Agent"] -->|findings| B2["💻 Code Agent"]
        B2 -->|result| GOAL["🎯 Code change"]
    end
```

---

### Multi-Agent Ki Problems

Multi-agent mein context bikhar jaata hai, coordination mushkil ho jaata hai, aur ek agent ki galti doosron tak ripple karti hai.

![Context scattered, coordination harder, errors ripple](47-peer-context-scattered-errors-ripple.png)

![Har agent kya dekhta hai aur kya return karta hai](48-peer-what-agents-see-return.png)

Dhyan rakho ki important details summary ke waqt gayab na ho jaayein. Aur agents ke paas unlimited context nahi hota, isliye sab kuch broadcast nahi kar sakte.

![Context unlimited nahi hai](49-context-not-unlimited.png)

---

## Kab Kaunsa Pattern Chunein

![Workflow ka rule: steps map ho sakte hon toh](51-decision-workflow-first.png)
![Autonomous agent: result se next action decide ho](52-decision-autonomous-when-result-decides.png)

Ye decision flow yaad rakho:

```mermaid
flowchart TD
    Q1{"Steps pehle se map ho sakte hain?"} -->|Haan| WF["🔧 Workflow<br/>(4 patterns mein se chuno)"]
    Q1 -->|Nahi, next step result pe depend karta hai| Q2{"Single agent kaam kar leta hai?"}
    Q2 -->|Haan| AG["🤖 Autonomous Agent<br/>ReAct ya Plan and Execute"]
    Q2 -->|Nahi, evals se fail hota hai| MA["👥 Multi-Agent<br/>Hierarchical ya Peer-to-Peer"]
```

| Situation | Pattern |
|---|---|
| Business process ke steps clear hain | Workflow |
| Request ki category se path decide hota hai | Routing |
| Independent checks, latency kam chahiye | Parallelization |
| Output ko quality check se pass hona hai | Evaluator-Optimizer |
| Investigation jahan har result se next step badlta hai | ReAct |
| Bada task jisme pehle plan chahiye | Plan and Execute |
| Bade task ko todkar specialized workers | Hierarchical |
| Debate aur diverse perspectives chahiye | Peer-to-Peer |

Simple rule: Workflow jab tak chal sakta hai tab tak wahi use karo. Autonomous agent tab jab result se next action badalta ho. Multi-agent tab jab single agent fail ho.

![Autonomous agent ka high agency zone](53-decision-autonomous-high-agency.png)
![Multi-agent sirf tab jab single agent fail ho](54-decision-multiagent-only-when-fails.png)
![Control se agency ka spectrum, multi-agent sabse zyada agency](55-decision-multiagent-only-when-fails-2.png)

---

## Interview Mein Kya Bolna Hai

Achha jawab aisa hoga:

"Main pehle workflow se shuru karunga kyunki steps clear hain, aur har step testable aur auditable rahega. Agar next action discovery pe depend karta hai toh ReAct use karunga, aur lamba task ho toh plan and execute. Multi-agent sirf tab lunga jab evals se dikhe ki single agent fail hota hai, kyunki coordination ka cost bahut hai. Aur hamesha agency aur human control ka balance rakhunga, stakes ke hisaab se."

---

## Recap

| Concept | Ek Line Mein |
|---|---|
| Agency vs Control | AI ko kitna faisla lene doge, aur human kitna rakhoge |
| Workflow | Developer steps define karta hai, LLM sirf kuch points pe |
| Prompt Chaining 🔗 | Output se output, stage by stage |
| Routing 🔀 | Category decide karti hai path |
| Parallelization ⚡ | Independent kaam ek saath |
| Evaluator-Optimizer 🔁 | Generate, check, revise, repeat (cap ke saath) |
| ReAct 🧠🛠️ | Reason, act, observe, repeat |
| Plan and Execute 📋 | Pehle plan, phir execute |
| Hierarchical 🧑‍✈️👷 | Supervisor aur sub-agents |
| Peer-to-Peer 👥 | Flat agents jo directly debate karte hain |
| Multi-agent rule | Sirf tab jab single agent fail ho |
