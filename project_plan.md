# Project Plan

---

## 1. Project Title

**Email Action Plan Assistant with Chatbox and Paste-in Email Input**

---

## 2. Target User, Workflow, and Business Value

The target user is a business student, team member, or early-career professional who regularly receives emails containing requests, follow-up tasks, deadlines, or coordination details.

The workflow begins when the user receives an email that contains actionable information and ends when the user has a clear, structured understanding of what needs to be done, by whom, and by when. In many real situations, emails are long, informal, or mixed with background discussion, which makes it harder to identify the actual tasks.

This workflow matters because missed action items can lead to delays, unclear ownership, and poor coordination. A tool that turns unstructured email content into a structured action plan can improve execution quality, reduce confusion, and help users respond more effectively.

---

## 3. Problem Statement and GenAI Fit

This project will build an assistant that converts business email content into a structured action plan. Users will paste the email into a text area and optionally type a request in a chat-style input, such as “extract action items” or “show deadlines only.”

This task is a good fit for GenAI because emails are written in natural language and often contain implied tasks, incomplete information, or mixed levels of detail. A language model can interpret context, identify actionable content, and organize the result into a more usable format.

A simpler non-GenAI solution such as keyword matching or fixed rules would not be enough because business emails vary widely in tone, formatting, and wording. The same task may be expressed in many different ways, so the system needs flexible language understanding rather than only pattern matching.

---

## 4. Planned System Design and Baseline

The app will have two main input areas:

1. A large text box where the user pastes the full email  
2. A smaller chat-style prompt where the user can specify what they want, such as:
   - “extract action items”
   - “show deadlines only”
   - “who owns each task?”
   - “summarize this into a plan”

The output will be shown in structured sections, such as:

- **Summary**
- **Action Items**
- **Owners**
- **Deadlines**
- **Missing or Ambiguous Information**

The first version will focus on **single-turn interactions**. Each request will be handled independently rather than maintaining long multi-turn memory. This keeps the workflow narrow, easier to build, and easier to evaluate.

The system will use a prompt template that combines the pasted email text, the user’s short request from the chat-style prompt, and explicit instructions for formatting and uncertainty handling. For example, if a deadline is not clearly stated, the assistant should say **“Not specified”** rather than guessing.

### Course Concepts Integrated

**1. Anatomy of an LLM Call (Weeks 2–3)**  
This project will use a structured LLM call with a system prompt, explicit task instructions, and output constraints. The system prompt will define the assistant’s role as an email action-plan generator, require clearly labeled sections such as summary, action items, owners, deadlines, and missing information, and instruct the model not to invent details that are not supported by the email. This concept shows up directly in how the prompt is designed and how the output is controlled.

**2. Context Engineering (Week 3)**  
This project will combine two forms of context: the pasted email text and the user’s short chat-style instruction, such as “extract action items” or “show deadlines only.” The model will use both the source email and the user’s request to decide what to return and how to format it. This concept shows up in how the input is organized and how the system uses the user’s request to narrow the task.

**3. Evaluation Design (Week 6)**  
This project will use a rubric-based evaluation with a small test set and a realistic baseline. Outputs will be judged on completeness, accuracy, hallucination control, handling of missing information, and usefulness for execution. This concept shows up in the test cases, scoring rubric, and direct comparison between the structured system and a simple free-form AI summary baseline.

### Baseline

The baseline will be a generic LLM summarization approach. It will take the pasted email and produce a normal free-form summary with a simple prompt such as **“Summarize this email.”** It will not use structured output rules, explicit field labels, or special handling of uncertainty.

### Planned App

The final app will be a small interactive web app, likely in Streamlit. The user will paste an email into a large text area, optionally enter a short natural-language request in a chat-style box, and receive a structured action plan. This makes the system feel conversational while keeping the task narrow and business-focused.

---

## 5. Evaluation Plan

Success means that the system produces outputs that are more useful for execution than a basic AI summary. In particular, the improved system should better identify action items, avoid inventing details, and make unclear information visible.

The evaluation will measure:

- **Completeness:** Does the system capture all major action items in the email?
- **Accuracy:** Are the extracted tasks and details interpreted correctly?
- **Hallucination Control:** Does the system avoid inventing owners, deadlines, or requirements that are not in the email?
- **Handling of Missing Information:** Does it correctly mark unclear or missing details instead of guessing?
- **Usability:** Is the output easier to act on than a free-form summary?

The test set will include around 8 to 12 examples. These will include normal emails, long emails, vague emails, and emails with partially missing information.

To compare against the baseline, both systems will be run on the same email set. Their outputs will then be scored using the same rubric. The goal is to show that the structured assistant is not just readable, but more execution-ready and more trustworthy than a generic summary.

---

## 6. Example Inputs and Failure Cases

### Example Inputs

**Example 1: Clear task assignment**  
An email that clearly says one team member should prepare slides by Friday and another should review the budget by Wednesday.

**Example 2: Tasks without deadlines**  
An email that lists several follow-up actions but does not specify when they are due.

**Example 3: Long email with mixed content**  
A long email that contains background context, meeting recap, and two or three embedded action items.

**Example 4: User asks for a filtered output**  
The pasted email contains several tasks, and the user types “show deadlines only” in the chat-style prompt.

**Example 5: Vague ownership**  
An email says “someone should follow up with the client,” but does not clearly identify who is responsible.

### Likely Failure Cases

**Failure Case 1: Highly ambiguous wording**  
The email suggests ideas or next steps but does not clearly state which ones are real commitments.

**Failure Case 2: Implied but unstated ownership**  
The email assumes prior team context, so the responsible person is obvious to humans in the organization but not explicitly named in the text.

**Failure Case 3: Indirect deadlines**  
The email uses vague timing such as “soon,” “next week,” or “before the meeting,” which may be difficult to convert into precise deadlines.

---

## 7. Risks and Governance

The main risk is that the assistant may misinterpret unclear language or treat suggestions as confirmed tasks. Another risk is that it may appear more certain than it should be, especially when an email is vague or incomplete.

This system should not be fully trusted for high-stakes decisions without human review. It is meant to support task understanding, not replace professional judgment.

To reduce these risks, the system will include the following controls:

- It will not invent missing information
- It will explicitly label unclear fields as **“Not specified”** or **“Ambiguous”**
- It will separate confirmed action items from uncertain information where possible
- It will present outputs as assistance for review, not final truth

For privacy and governance, the project will use synthetic or non-sensitive example emails. No private or confidential business email data should be used in the repository. API costs will be managed by keeping the app lightweight and limiting unnecessary repeated calls.

---

## 8. Plan for the Week 6 Check-in

By Week 6, I expect to have a first working version of the app that includes:

- A large text input area for pasted email content
- A smaller chat-style prompt for the user request
- A working LLM call that produces structured output
- A first prompt design with clear output sections
- A small evaluation set of at least 5 to 8 email examples
- A baseline version that produces a normal free-form summary
- An initial comparison on a few sample cases showing where the structured version performs better or fails differently

At that stage, I may not have the final polished UI or full evaluation appendix, but I should have a functioning prototype, an initial rubric, and an early baseline comparison that can be discussed.
