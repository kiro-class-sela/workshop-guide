# Part 4: Model, Context and Credits

[עברית](part-4.he.md)

## What this workshop is for

- Three things decide what a request costs: the model, what the agent carries in its context, and how much it does.
- A lighter model can give the same answer for fewer credits. You check when that is true.
- Knowledge that loads only when it is needed is paid for only when it is used.

## What you do

You ask the same question three times. Each time you change one thing, and you measure.

## Before you start

**If you continue in your own folder:** nothing to prepare. You use the `booking-rules` steering file from part 2.

**If you start from the repository:**

```
git clone https://github.com/kiro-class-sela/roombook-4-start
```

## The question

You use this question in steps 1 and 2. It does not change any file.

```
Explain how a weekly series is booked, from the HTTP request to the JSON file. List every class it passes through, in order, and what each one checks.
```

## Step 1. Measure

1. Start a new session (the **+** at the top of the chat panel).
2. Check the three menus at the bottom of the chat box: the model is **Auto**, the agent is **Default**.
3. Send the question.
4. Write down the numbers in the table at the end of this page:
   - **Est. Credits Used** and **Elapsed time**, under the answer.
   - **Context Usage**: move the mouse over the small circle at the bottom of the chat box.

## Step 2. A lighter model

1. Start a new session.
2. Open the model menu, where it says **Auto**. Every model has a multiplier next to it. Choose a model with a lower multiplier.
3. Send the same question.
4. Write down the same numbers.

### Look

- How much did the credits change? How much did the time change?
- Did Context Usage change?
- Read both answers. Is the cheaper one good enough for this question?

Set the model back to **Auto** before the next step.

## Step 3. Context that loads only when it is needed

### The situation

The steering file `booking-rules.md` is loaded into every session, also when the question has nothing to do with the booking rules.

### What to do

Ask Kiro in the chat, in your own words, to change the file so that it is loaded only when Kiro works on the code files of `RoomBook.Core`.

### Check

In the file: open `.kiro/steering/booking-rules.md`. The top of the file no longer says `inclusion: always`.

In a run. Start a new session for each request, and do not attach a file with `#`.

| What you send | What you should see |
|---|---|
| `Which rooms have a projector?` | `booking-rules.md` is not in **Included Steering** |
| `What does BookingRules.cs check?` | Kiro reads the file. Right after **Read File**, a second **Included Steering** appears, with `booking-rules.md` |

The file is loaded when Kiro itself reads a file that matches. Attaching the file with `#` does not load it.

## Your numbers

| | Step 1, Auto | Step 2, lighter model |
|---|---|---|
| Model | Auto | |
| Est. Credits Used | | |
| Elapsed time | | |
| Context Usage | | |

## If you are stuck

Clone `roombook-5-start` and open it in Kiro. The steering file is already set to load only when it is needed.

```
git clone https://github.com/kiro-class-sela/roombook-5-start
```
