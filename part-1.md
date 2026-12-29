# Part 1: The Agent Loop

[עברית](part-1.he.md)

## What this workshop is for

- An agent chooses its own steps. Watch how many tools it uses to answer one question.
- What is in the context changes how the agent works. The same question costs less when the answer is already loaded.
- You stay in control. You choose what the agent sees, you approve its changes, and you can go back.

## What you do

You ask Kiro the same question twice: once on a project it does not know, and once after it has steering files. Then you point it at a file, plan a change, make a change with approval, and undo it.

You do not run the project. If Kiro tries to build it and the build fails, that is fine. Carry on.

## Before you start

1. Open a terminal and clone the repository:

   ```
   git clone https://github.com/kiro-class-sela/roombook-1-start
   ```

2. Open Kiro. Choose **File**, then **Open Folder...**, and pick the `roombook-1-start` folder.
3. Close any other folder or file that is open in Kiro.
4. Open the chat panel. At the bottom of the chat box there are two menus: the agent and the permission mode. Check that the agent is **Default**.

## Step 1. Ask

1. Send this:

   ```
   Who can cancel a booking, and until when?
   ```

2. Wait for the answer.
3. Under the answer, read three numbers and write them in the table at the end of this page:
   - the number of tool calls
   - **Est. Credits Used**
   - **Elapsed time**
4. Move the mouse over the small circle at the bottom of the chat box. It shows **Context Usage**. Write the percentage in the table.
5. Click the tool calls line to open it. Look at what Kiro searched and which files it read.

## Step 2. Generate

In this step you create files that are called steering. Part 2 explains what they are. For now, only watch what they change.

1. Open the Kiro panel in the side bar (the Kiro icon).
2. Move the mouse over **AGENT STEERING & SKILLS**. A **+** appears on the right. Click it.

   Use the **+** of AGENT STEERING & SKILLS, not the one of SPECS.

3. In the list that opens, choose **Project steering files**.
4. Wait until Kiro finishes. You now have three files in `.kiro/steering`: `product.md`, `tech.md` and `structure.md`.
5. Open `product.md` and read it. Then close it.

## Step 3. Ask again

1. Click the **+** at the top of the chat panel. A tab named **New Session** opens.
2. Send the same question:

   ```
   Who can cancel a booking, and until when?
   ```

3. Above the answer you see **Included Steering**, with the three files.
4. Write the three numbers in the table. Compare them with step 1.
5. Move the mouse over the small circle again. **Steering files** now takes part of the context.

## Step 4. Point

Stay in the same session.

1. In the chat box, type `#`.
2. In the menu, choose **File**.
3. Type `JsonBookingRepository` and pick `JsonBookingRepository.cs`.
4. After it, type the question and send:

   ```
   How are bookings saved?
   ```

5. Open the tool calls of the answer and check: did the agent answer from the file you attached, or did it also read other files? Both are fine. The file you attach sets where it starts, not where it stops.
6. Compare with the tool calls and the credits of step 1.

## Step 5. Plan

Stay in the same session.

1. Open the agent menu at the bottom of the chat box and choose **Plan**.
2. Send this:

   ```
   Plan how to let a booking request equipment, such as a projector.
   ```

3. Kiro explores the code first. This takes about a minute.
4. Kiro asks you a few questions. Answer them the way you want. A short answer such as `1a, 2a, 3b` works.
5. Read the plan. Check that no file in the project changed.

Do not ask Kiro to carry out the plan.

## Step 6. Change

Stay in the same session.

1. Open the agent menu and choose **Default**.
2. Open the permission menu, to the right of the agent menu, and choose **Supervised**.
3. Send this:

   ```
   Add an endpoint that returns one room by its id.
   ```

4. Wait until you see **Review changes** at the bottom of the chat. Do not accept yet.

## Step 7. Review

1. Click **View changes**. Read the change in `RoomsController.cs`.
2. Click **Accept**.
3. Kiro may now check its work, and may try to build the project. If the build fails, leave it.

## Step 8. Go back

1. In the chat, scroll up to your request from step 6.
2. Above it there is a line that says **Checkpoint**, with **Restore** on the right. Click **Restore**.
3. Read the message, then click **Confirm**.
4. Open `RoomsController.cs`. The new endpoint is gone. The request is also gone from the chat.

## Your numbers

| | Step 1, no steering | Step 3, with steering |
|---|---|---|
| Tool calls | | |
| Est. Credits Used | | |
| Elapsed time | | |
| Context Usage | | |

## If you are stuck

Clone `roombook-2-start` and open it in Kiro. It has the steering files ready. Continue from step 4.

```
git clone https://github.com/kiro-class-sela/roombook-2-start
```

## If you work in the terminal

- Start Kiro with `kiro-cli` in the project folder.
- Step 2: there is no menu. Send: `Create the foundation steering files for this project: product, tech and structure.`
- Step 5 and step 6: change the agent with `/agent`.
- Step 6: change the permission mode with `/permissions`.
- Step 8: use `/rewind`. It brings back the conversation. It does not bring back the files.
