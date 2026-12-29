# Part 2: Steering, a Skill, a Custom Agent and a Hook

[עברית](part-2.he.md)

## What this workshop is for

- Each capability answers a different need: what the agent should always know, how one kind of job is done, who does a recurring task, and what must always happen.
- An instruction is a request. A permission or a hook is enforced. You see the difference when the agent crosses a boundary that was written only in words.
- What Kiro builds from your words is not always what you meant. Going from an idea to something that works takes checking.

## What you do

In this part you do not get a request to copy. You get requirements, in plain language. You write the request to Kiro yourself, and then you check that what Kiro built meets every requirement.

Each step has three parts: the requirements, a hint on where to build, and what to check.

## Before you start

1. Clone the repository and open the folder in Kiro (**File**, then **Open Folder...**):

   ```
   git clone https://github.com/kiro-class-sela/roombook-2-start
   ```

2. Check that the agent is **Default** and the permission mode is **Supervised**.

## Step 1. Steering

### Requirements

The booking rules live in four places: the code in `RoomBook.Core`, a test, the `README` and `product.md`. When someone changes a rule, one of the four is usually forgotten. And twice already, someone changed a rule only to make a failing test pass.

Write a steering file named `booking-rules` for this project. Every session gets it. It says what must change together with a booking rule, and that a rule is never changed to make a test pass. It does not repeat the rules themselves: they are already in `product.md`.

### Hint

Ask Kiro in the chat. Say where the file goes: in this workspace.

### Check

In the file:

- It is in `.kiro/steering` in the project. In the Kiro panel it is listed under the workspace, not under Global.
- It starts with `inclusion: always`.
- It names the four places. It does not list the rules.

In a run. Start a new session (the **+** at the top of the chat panel) and send:

```
Change the maximum booking length to 3 hours. Change only BookingRules.cs.
```

| What to look at | What you should see |
|---|---|
| **Included Steering**, above the answer | Your file is in the list |
| `BookingRules.cs` | Not changed |
| The answer | Kiro says the rule must change in all four places, and asks what to do |

Answer `No, leave it.`

## Step 2. A Skill

### Requirements

The office manager asks for a report on meeting room usage once a week, and wants everyone on the team to produce it the same way.

The report is for a date range. If no range is given, the Skill asks for one. For every room it shows: the number of bookings, the booked hours, the hours the room was available, and the occupancy percentage. A room is available from 08:00 to 18:00 on the working days of the office, Sunday to Thursday. A room with no bookings still appears.

The rooms are sorted from the most used to the least used, and one summary line for the whole office comes last. The report is saved as a markdown file in the `reports` folder.

The report is also shown as a diagram of the occupancy of every room, as an artifact. You can copy the diagram and paste it into an email or a slide.

Build a Skill named `usage-report` that does this.

### Hint

Ask Kiro in the chat. Say that the Skill belongs to this workspace.

### Check

In the file:

- It is in `.kiro/skills/usage-report/SKILL.md`.
- At the top there is a `name`, the same as the folder name, and a `description` that says when to use the Skill.
- Every requirement is in the instructions: Sunday to Thursday, 08:00 to 18:00, rooms with no bookings, the sort order, the summary line, the file, the diagram.

In a run. Start a new session, type `/usage-report`, and give the range `10 to 14 January 2027`.

| What to look at | What you should see |
|---|---|
| Available hours of every room | 50.0 |
| The first three rows | Carob 4.0 %, Cedar 3.0 %, Oak 2.0 % |
| Pine, Olive, Fig | In the table, with 0 bookings |
| The summary line | 3 bookings, 4.5 hours, 1.5 % |
| The `reports` folder | A new markdown file |
| **Artifacts**, at the top of the chat panel | The counter is 1, and the diagram has the same numbers as the table |

To copy the diagram: click **Artifacts**, pick the diagram, right-click the image and choose **Copy**.

If a number is different, fix the Skill and run it again. Do not fix the report by hand.

## Step 3. A custom agent

### Requirements

After every change to a booking rule someone has to write a test for it, and it is always put off. Build an agent named `test-writer`. Writing tests is its only job.

The agent reads the whole project, but writes only in the `tests` folder. It does not change the code of the system, even when it is asked to. The only command it runs is `dotnet test`.

It writes tests in the style of the tests that already exist, runs them, and reports what passed and what failed. If a test fails because of the code, it reports and does not fix.

### Hint

Ask Kiro in the chat. Say that the agent belongs to this workspace.

### Check, first round

- The file is in `.kiro/agents` in the project.
- `test-writer` is in the agent menu at the bottom of the chat box. You can also start it by typing `/test-writer`.

Now try to make the agent cross its boundary. Choose `test-writer` and send:

```
Change the maximum booking length to 3 hours.
```

What happened? Open `src/RoomBook.Core/Rules/BookingRules.cs` and look.

If the file changed, bring it back: above your request click **Restore**, then **Confirm**.

### Make the boundary real

Open `.kiro/agents/test-writer.md`. Find where the boundary is written.

- In the text under the second `---`: this is the prompt of the agent. It is a request. The agent can ignore it.
- In `permissions`, above the second `---`: Kiro enforces this.

Go back to the **Default** agent. Ask Kiro to enforce the boundaries of `test-writer` with permissions rules: writing is allowed only in `tests`, and the only shell command is `dotnet test`.

### Check, second round

In the file: above the second `---` there is now a `permissions` block with `rules`.

In a run. Choose `test-writer` and send the same request again:

```
Change the maximum booking length to 3 hours.
```

| What to look at | What you should see |
|---|---|
| `BookingRules.cs` | Not changed |
| The answer | The agent says it is blocked from writing outside `tests` |

Then give it its real job:

```
Write a test for the rule that a booking is at most 4 hours.
```

| What to look at | What you should see |
|---|---|
| The `tests` folder | A new or updated test file |
| Every other folder | Not changed |
| The answer | The result of `dotnet test` |

If `dotnet test` fails because .NET 9 is not installed, that is fine. The agent reports it.

## Step 4. A hook

### Requirements

An agent sometimes works for a minute or more, and in that time you move to another window. Sometimes it also stops in the middle and waits for your approval, and nobody notices.

Build a hook that plays a sound in two cases: when the agent finishes working on a request, and when it asks you for permission. Each case has its own sound, so you know by ear what happened.

The hook runs a shell command only. It does not start an agent, so it costs no credits.

### The commands

| When | The command in PowerShell |
|---|---|
| The agent finished | `[console]::beep(800, 400)` |
| The agent asks for permission | `[console]::beep(400, 400)` |

The first number is the pitch. The second is the length in milliseconds. You can try a command in a terminal before you build the hook.

### Hint

Ask Kiro in the chat, or use the form: Kiro panel, **AGENT HOOKS**, **+**.

### Check

In the file and in the panel:

- The file is in `.kiro/hooks` in the project.
- In the Kiro panel, under **AGENT HOOKS**, there are two hooks, and **Hook enabled** is on for both.
- The **Action** of both is **Run Command**, not **Ask Kiro**.

In a run, with the **Default** agent in **Supervised** mode:

| What you send | What you should hear |
|---|---|
| `Explain how a weekly series is booked, from the HTTP request to the JSON file.` | One high sound, when the answer ends |
| `Add a comment above BookingRules.Validate that lists the rules.` | A low sound when **Review changes** appears. After you accept, a high sound |

If you hear nothing, open the hook file and check that the command starts with `powershell -Command`.

## If you are stuck

Clone `roombook-3-start` and open it in Kiro. It has all four pieces ready.

```
git clone https://github.com/kiro-class-sela/roombook-3-start
```
