# Build a Job Application Workbench in 2 Minutes (Pipeline Board + Step Tracking + Tracker Sync)

The exhausting part of job hunting is not sending applications. It's forgetting what you already applied to.

Did I look at this role already? When does that one close? Did the submission actually go through? Two weeks later the posting is gone, and the job description with it.

So I had Muse build me a job application workbench. It's mainly a board. I tell Muse in chat which role to apply to. I don't fill anything in on the page myself.

## What it does

Stats at the top. How many roles are waiting for a decision, how many applied, how many closing soon, how many skipped.

Roles are grouped by status. To decide, preparing, applied, on hold, skipped. Each role shows company, title, location, posting date, deadline, application link, and current status. Deadlines that are near or past turn red.

Open a role and you see the full job description, notes, and progress on every step. There are seven steps. Verify the role is still open. Read the full description and check hard requirements. I decide: apply, hold, or skip. Prepare materials. Submit. Verify success. Update the tracker. Each step can be checked off and annotated.

It also syncs with my job tracker spreadsheet. Once every morning. Syncing preserves the steps and decisions I already checked. It never overwrites them. After a successful application, it writes the application date, status, and notes back to the tracker, then reads it back to confirm.

## Why it's worth building

Job hunting is a long pipeline. Finding a role is only step one. Then comes deciding, preparing, submitting, confirming, recording. Break any step and something goes wrong. Applying twice to the same role. Missing a deadline. Not knowing whether a submission worked.

This workbench puts every step in plain sight. Open my phone and I know what needs a decision today, what is closing soon, and what is already applied.

I also locked in a few application rules. Only apply to roles on the employer's official careers page. Read the full job description before applying. If a cover letter or extra material is required, tell me first, don't submit. Show me the complete filled record before submitting. Fill everything truthfully. After submitting, report the confirmation status and application number.

The rules live inside the prompt, so Muse follows them every time. I don't have to repeat myself.

## How to get it

Just copy the prompt below and send it to your Muse. It will build your own version. The sample companies are placeholders. Swap in your own. You don't need to understand every detail first. Get a first version running, then adjust it slowly.

```text
Build me a "Job Application Workflow" Space, mobile-first, to manage the full pipeline from finding a role to deciding, applying, and recording it. It's mainly a board. I tell Muse in chat which role to apply to. I should not need to add roles manually on the page.

Page structure:
1. Stats at the top: roles to decide, number applied, number closing soon, number skipped.
2. Roles grouped by status: to decide, preparing, applied, on hold, skipped.
3. Each role shows: company, title, location, posting date, deadline, application link, current status.
4. Roles with near or past deadlines are clearly marked red.
5. Opening a role shows the full job description, notes, and progress on each step.

Workflow steps for each role:
1. Verify the role is still open
2. Read the full job description and check hard requirements like experience, language, and education
3. I decide: apply, hold, or skip
4. Prepare resume and application materials
5. Submit the application
6. Verify the submission succeeded
7. Update the job tracker

Interactions:
1. Each role has "Apply / Hold / Skip" actions.
2. Each step can be checked and unchecked, with notes.
3. Application link, deadline, notes, and job description can be edited.
4. Roles can be added manually, but mainly Muse enters them from chat.
5. Data persists. Refreshing must not lose anything.

Syncing with my job tracker:
1. Sync roles from my job tracker once every morning.
2. During sync, preserve the steps and decisions I already checked on the page. Don't overwrite them.
3. After a successful application, write the application date, status, and notes back to the tracker, then read it back to confirm.
4. Tracker format: application date stays empty until applied; after applying, record the date and days since; deadline is red while unapplied and returns to normal color after applying; save the full job description so it can be viewed after the posting goes offline.

Application rules:
1. Only apply to roles on the employer's official careers page, not roles that only exist on aggregator sites, unless I agree separately.
2. Read the full job description before applying and check hard gates.
3. If a cover letter, essay, or extra material is required, tell me first. Don't submit directly.
4. Show me the complete filled record for confirmation before submitting.
5. Fill everything truthfully. Don't change facts like graduation dates or work dates.
6. After submitting, report the confirmation status, application number, and where it was recorded in the tracker.

Sample data:
- Sample Company A: Data Analyst, to decide, deadline this Friday
- Sample Company B: Product Manager, applied, waiting for reply
- Sample Company C: Operations Specialist, on hold
- Sample Company D: Sales Representative, skipped

Visual requirements:
Opening it on a phone should immediately show what needs a decision today, what is closing soon, and what is already applied. No horizontal scrolling, no big decorative blocks.
```

## One thing before you start

This guide shares a method, not a software installer. The actual building and tracker syncing is done by your own AI assistant. How far it gets depends on how much of your tracker it can access. If it can't connect yet, have it explain exactly where it's stuck instead of filling the page with fake data.
