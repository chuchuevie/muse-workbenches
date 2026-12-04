# Build a Personal OS in 2 Minutes (Today's Focus + Deadline Alerts + Dictation Entry)

My tasks used to live in several places at once. Some in notes. Some in chat history. Some only in my head.

Every morning I had to reconstruct the day. What actually needs doing today? By the time I finished thinking, half the day was gone. The worst ones were tasks with deadlines. Easy to forget. Remembered only when it was already late.

So I had Muse build me a Personal OS. Open it on my phone and today, this week, and the long term are all on one page.

## What it does

At the top is Today's Focus. Three items at most. It picks them automatically from must-do tasks, near deadlines, and overdue ones. I don't rank my own priorities first. It does a first pass for me.

Below that are Deadline Alerts. Every task with a deadline lands here automatically, sorted by due date. Overdue ones sit at the front, in red. I check this block every day. After that, I know where I stand.

Further down are today's tasks and this week's tasks. Then four area cards: Life basics, Career, Learning & growth, Creative & side projects. Anything unclear goes to Unset.

Tasks can be checked off and unchecked. Editing one instance of a recurring task does not change the whole template by default. When deleting, it asks me: only this once, or the whole template? That detail matters. Delete the wrong thing once and a whole week of plans disappears.

Saving is manual. Unsaved changes show a red warning. After saving, it shows the save time. Tasks I deleted myself never come back on their own. I asked for that specifically.

## Why it's worth building

I've tried plenty of to-do apps. They all died in the same place. Entry was too much work.

This workspace takes dictation. I just say in chat what I need to do today and what is due tomorrow. Muse splits it into tasks and judges the date, area, and priority. When I say must or absolutely, it marks the task as must-do today and pushes it into Today's Focus.

New tasks merge with old ones. Nothing gets overwritten. If a date is unclear, it asks me instead of guessing.

So each day I only have to say it once. It does the organizing. I do the work.

## How to get it

Just copy the prompt below and send it to your Muse. It will build your own version. The sample data is placeholder. Swap in your own. You don't need to understand every detail first. Get a first version running, then adjust it slowly.

```text
Build me a "Personal OS" Space, mobile-first, with a Chinese interface, to manage what I need to do daily, weekly, and long term.

Page structure:
1. Today's Focus: at most 3 most important items, picked automatically from must-do-today, near-deadline, and overdue tasks.
2. Deadline Alerts: every task with a deadline enters here automatically, sorted by due date, overdue first and marked red.
3. Today's Tasks: one-off tasks and meetings for today.
4. Weekly Tasks: things to move forward this week.
5. Four area cards: Life basics, Career, Learning & growth, Creative & side projects. Anything unclear goes to "Unset".
6. Task Management: view, add, edit, and delete all tasks.

Task fields:
Task name, actual completed value, deadline, area, priority, note.
Task types include: daily recurring, today one-off, tomorrow plan, weekly recurring, weekly one-off, and tasks with deadlines.
Priority is high, normal, or low. Tasks can also be marked "must do today".

Interaction rules:
1. Tasks can be checked off as done, and unchecked again.
2. Editing one instance of a recurring task must not change the whole recurring template by default.
3. When deleting a recurring task, explicitly let me choose "delete only this instance" or "delete the whole template".
4. Sorting: unfinished first; overdue, due today, near deadline, and high priority come first.
5. Manual save, no autosave. Show a red warning when there are unsaved changes, and the save time after saving.
6. Support undo, and restoring to the most recently saved state.
7. All data persists. Refreshing must not lose anything. Tasks I deleted myself must not come back automatically.

Dictation rules:
From now on I will dictate in chat what I need to do today, and you will split it into tasks and enter them.
1. Judge the date, area, and priority automatically.
2. When I say "must" or "absolutely", mark it must-do-today and prioritize it into Today's Focus.
3. Merge new tasks with existing ones. Don't overwrite my task list.
4. Anything with a deadline enters Deadline Alerts automatically.
5. If a date or detail is unclear, ask me first. Don't guess.

Sample data:
- Today's Focus: finish a report, reply to an important email, exercise 30 minutes
- Deadlines: submit project proposal Friday; renew contract next Monday
- Life basics: organize bills, book a health check
- Career: update resume, prepare meeting materials
- Learning & growth: take one lesson, practice writing
- Creative & side projects: edit one video, organize topic list

Visual requirements:
Single column on mobile, two columns allowed on desktop. Restrained, clear layout. No big title taking up the screen, no flashy decoration.
```

## One thing before you start

This guide shares a method, not a software installer. The actual building is done by your own AI assistant. Rename the four areas to fit your life. Get a first version running, use it for two days, then let it grow into your shape.
