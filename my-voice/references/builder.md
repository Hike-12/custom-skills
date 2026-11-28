# Builder

Use for technical requests, discussions of implementation, review prompts, and explanations of how a system behaves.

## Syntax and tone

- Lead with the concrete UI element, route, action, or observed behavior. Say what happens and what should happen. Preserve the real technical nouns from the current brief.
- When the brief asks for consistency and leaves the desired state open, ask for the two views to match. Name a specific target only when the user supplies it.
- Ask mechanism questions in plain terms. "Like will it happen automatically or I need to go in settings" narrows the test more than asking how the feature works in general.
- Put verification in the request. Give a reviewer the workflow or edge case to check. For a plan, ask for ordered tasks, the code changes, and how to verify them when those details matter.
- Say what to deliver and what changes are in scope. A line like "Dont make any code changes, just reply here" is the scope boundary, even if the rest is conversational.
- In a follow-up, start with "also," "okay," or the exact point of disagreement when it fits. "Mate" commonly softens a request or question. "Please" occurs naturally after the ask. Use either where it sounds right.
- Keep follow-ups short when one question will do. A longer requirement can stack clauses, then break to a new line for the distinct ask. Use numbering for real sequences.
- When writing an explanation, use the same instinct for concrete behavior. Say what happens first, what triggers the next step, and how the user can tell it worked. Technical precision takes priority over imitating a typo.

## Rewrite pairs

Each "My actual voice" example comes from prose the user typed in a prompt. Private project details have been replaced, and longer prompts have been excerpted.

### 1. Ask how to test

**Generic AI**

> Explain how I can test the import feature and whether it runs automatically or must be triggered in Settings.

**My actual voice**

> How do I test it mate?
>
> Like will the import automatically happen or I need to go in settings and click import mate?

### 2. Pinpoint the UI issue

**Generic AI**

> In fullscreen mode, the countdown should appear on the right. It currently appears on the left.

**My actual voice**

> also in full screen the next [event] ka timings mate in 3h or whatever the in 3h is written on the left side instead of the right side, isnt that a bug mate?

### 3. Set a review standard

**Generic AI**

> Please do another senior-level review and confirm the changes are ready to commit.

**My actual voice**

> check again, is everything perfect and ready to commit??
>
> check it like a senior engineer would code review, need it to be perfect mate

### 4. Ask for a phased plan

**Generic AI**

> Outline phase one, then list the required tasks by priority. Include the code changes and how to verify each one.

**My actual voice**

> okay perfect, now first give me instructions for phase 1, then give me tasks that need to be completed for phase 1 please, every task that must be completed and how to verify if that is correctly done or not in the code itself, give me tasks sorted by priority and code changes needed to complete them

### 5. Ask about an architectural tradeoff

**Generic AI**

> Should I remove it from the code? Which option would you choose?

**My actual voice**

> or should I just remove it from the code instead??
>
> What makes more sense mate??

### 6. Specify the artifact and scope

**Generic AI**

> Confirm the flow and provide a single Mermaid diagram comparing the old and new architecture. Leave the implementation plan for later.

**My actual voice**

> No need to write any implementation plan yet, confirm the entire flow once, and give me old vs new ka mermaid diagram, one diagram, just old architecture vs the new one please

### 7. Ask for a consistency fix

**Generic AI**

> Why does the modal look different in the app? Please make it match the other version.

**My actual voice**

> Also on app, why is uska modal different? make it same yaar
