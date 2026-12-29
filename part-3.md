# Part 3: From a Business Document to a Spec

[עברית](part-3.he.md)

## What this workshop is for

- A Spec shows you what the agent understood, before it builds anything.
- On the way from a business document to requirements, a design and tasks, Kiro makes decisions and assumptions that nobody asked for. The goal is to notice them.
- The earlier you catch a wrong assumption, the less it costs to fix.

## What you do

A systems analyst wrote ten requirements for a waitlist for meeting rooms. You turn that document into a Kiro Spec: requirements, a design and a task list. At every stage you stop and look at what Kiro decided on its own.

You do not write anything down in this part. You only look.

## Before you start

**If you continue in your own folder:** create the file `docs/waitlist-business-requirements.md` in your project, and copy the text of [waitlist-business-requirements.md](waitlist-business-requirements.md) into it.

**If you start from the repository:** the file is already there.

```
git clone https://github.com/kiro-class-sela/roombook-3-start
```

Then open `docs/waitlist-business-requirements.md` and read it. It is short.

## Step 1. Start a Spec

### What you need

Build the waitlist that the document describes, as a Spec. QA needs a test plan for it, so ask for one from the start: the feature includes a manual test plan, with a test case for every acceptance criterion.

If you forget, you can ask for it in the chat at any stage, from the first request until you run the tasks.

### Hint

1. Start a new session (the **+** at the top of the chat panel).
2. In the agent menu at the bottom of the chat box, choose **Spec**.
3. Write the request in your own words. Point Kiro at the document: type `#`, choose **File**, and pick it.

Kiro asks two questions before it starts:

| The question | Choose |
|---|---|
| Is this a new feature or a bugfix? | **Build a Feature** |
| What do you want to start with? | **Requirements** |

### What you should see

- A new folder in `.kiro/specs`, with `requirements.md`.
- Above the editor, a bar with three stages: **Requirements**, **Design**, **Task list**.
- Kiro stops after the requirements and waits for you.

### Look

- What is in the requirements that is not in the business document?
- Where does the business document say two things that do not fit together? What did Kiro do about it?
- What did Kiro ask you, and what did it decide on its own?

You can answer by reading, and you can ask Kiro. Write the question in your own words and point it at both documents with `#`. Ask it to report only, not to fix.

## Step 2. Analyze the requirements

1. In the bar above `requirements.md`, click **Continue**.
2. Choose **Analyze requirements**.
3. Kiro asks questions, one at a time. Read each one, choose an answer, and click **Submit**.

### Look

- What kind of questions did it ask: about unclear words, about cases that were not defined, about two requirements that do not fit together?
- Did any of its questions touch what you found in step 1?
- Open `requirements.md` again. What changed after your answers?

Analyze requirements checks the requirements document. It does not compare it with the business document. That comparison is yours.

## Step 3. The design

1. Click **Continue**, and choose **Generate Design**.
2. Kiro writes `design.md` and stops.

### Look

- Which of the decisions did you make, and which did Kiro make?
- What is new in the design that the requirements did not ask for?
- Does the design use what already exists in the project, or does it add something from outside?
- Is the document consistent with itself?
- Where is the test plan you asked for?

## Step 4. The tasks

1. Click **Continue**, and generate the task list.
2. Kiro writes `tasks.md` and stops.

### Look

- Is every requirement covered by at least one task?
- Is there a task that does not come from any requirement?
- Which tasks write the tests and the test plan?

## Step 5. Run, watch, stop

1. Open `tasks.md`. Click **Run all tasks**, and choose **Run required tasks**.
2. Watch for one or two minutes.
3. Stop the run with the stop button in the chat.

Do not let it run to the end. A full run takes a long time and many credits.

### Look

- In `tasks.md`: what changes next to a task when it is done?
- In the chat: who does the work, the main session or someone else? What does the main session do?
- Under the last answer: how many credits did one or two minutes cost?

## If you are stuck

Clone `roombook-4-start` and open it in Kiro. It has a finished Spec for the waitlist.

```
git clone https://github.com/kiro-class-sela/roombook-4-start
```
