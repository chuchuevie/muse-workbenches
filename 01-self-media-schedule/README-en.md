# Build a Creator Publishing Schedule in 2 Minutes (Multi-Channel Calendar + Exclusivity Alerts + Drag to Reschedule)

The scariest part of being a creator is not running out of content. It's forgetting what goes out on which day.

Xiaohongshu today, Douyin tomorrow. A brand wants a draft on Friday and review on Saturday. And there are exclusivity periods. Post inside one and it's a problem. I used to keep all of this in my head, or dig through chat history.

So I had Muse build me a publishing schedule workspace. Open it on my phone and I can see everything.

## What it does

The page is a timeline grouped by date. What to post, write, film, and edit each day, all in one glance.

Every item has a channel tag. Xiaohongshu, Douyin, Instagram, Bilibili, each in its own color. You can filter by channel at the top. If the same content goes to two channels, it becomes two items, checked off separately.

Tap the circle on the left when something is done. The title gets crossed out and the row turns grey. Overdue items turn red. To reschedule, you don't open an editor. You hold the drag handle and drag the item to another day. It saves when you let go.

At the very top there is an exclusivity strip. It's small, just a thin band. One row per exclusivity period, brand, category, dates, and a thin bar underneath. If a scheduled post falls inside an exclusivity window, it automatically gets a small "inside exclusivity" marker.

## Why it's worth building

A schedule in your notes app is basically no schedule. Notes don't warn you about overdue items. They don't tell you a post clashes with an exclusivity period.

This workspace puts three things on one page. What to post. When to post it. What not to post. Open your phone, scan once, and you know what today looks like.

My favorite part: I don't fill it in myself. I dictate in chat. Draft on Friday, send it Saturday. Muse puts it on the right dates. Exclusivity periods work the same way. I say the dates, it adds them to the strip at the top.

## How to get it

Just copy the prompt below and send it to your Muse. It will build your own version. The brands in the examples are placeholders. Swap in your own. You don't need to understand every detail first. Get a first version running, then adjust it slowly.

```text
Build me a "Creator Publishing Schedule" Space, mobile-first, in a clean Personal OS style, to manage what I post, write, film, and edit each day, plus ad exclusivity periods.

Core structure:
1. Exclusivity alerts at the top of the page, then a publishing timeline grouped by date below.
2. The timeline runs from nearest date to furthest, showing the date, weekday, and "Today / Tomorrow" markers.
3. Each item has: title, date, type, channel, note, and done status.
4. Types include: publish, draft, film, edit, send for review, other.
5. Channels include: Xiaohongshu, Douyin, Instagram, Bilibili, and more can be added later.
6. Each channel gets a different colored tag. Filter by channel at the top, showing how many items each channel has.
7. If the same content goes to two channels, split it into two items. Don't merge them.

Interactions:
1. A + button at the bottom right to add an item anytime.
2. Tap an item to edit its title, date, type, channel, and note, or delete it.
3. A done circle on the left of each item. Tapping it crosses out the title and greys the row. Tap again to undo.
4. Show today's to-do count and completion progress at the top.
5. Overdue unfinished items turn red.
6. A drag handle on the left of each item. On mobile, hold and drag to move an item to another date or reorder within a day. Save automatically on release.
7. All data must persist. Refreshing must not lose anything.

Exclusivity alerts:
1. The exclusivity area stays fixed at the very top, but takes only a small height. No big cards.
2. Make it a compact horizontal timeline: one row per period, brand and category on the left, short dates on the right, a thin bar below.
3. Don't stuff text into the thin bar. Don't overflow the phone width.
4. Mark today's position on the timeline. Only show start and end dates below the axis.
5. Each period can be added, edited, and deleted, with fields for brand, category, start date, end date, and note.
6. Notes must support rules like "7 days before and after" and "one month of exclusivity after posting".
7. If a scheduled post falls inside an exclusivity window, give it a small "inside exclusivity" marker.

Dictation rules:
From now on I will dictate in chat and you will enter it into this Space. I should not have to open the page and fill it in.
1. When I say which channel posts or drafts on which day, add or update that item.
2. When I give exclusivity dates, add them to the horizontal timeline at the top.
3. If a date or brand name is unclear, ask me first. Don't guess.

Sample data to start with, which I will replace with my own later:
- Today: Xiaohongshu publish Estée Lauder ad; Xiaohongshu Starbucks visit post written and sent for review
- Tomorrow: Xiaohongshu publish travel guide; Douyin publish travel guide; Xiaohongshu write Nike draft
- Saturday: Xiaohongshu send Nike draft
- Dec 10: Xiaohongshu publish Nike post
- Dec 11: Xiaohongshu publish Haidilao visit post
- Exclusivity: Nike, sneakers, Dec 3 to Dec 17, note 7 days before and after
- Exclusivity: Estée Lauder, skincare, posted Nov 17, exclusivity ends Dec 17, note one month after posting

Visual requirements:
Works the moment it opens on a phone. No horizontal scrolling. Restrained, clear layout. Nothing flashy, no big blocks taking up the screen. The exclusivity area especially must stay small. It's a reminder, not a feature.
```

## One thing before you start

This guide shares a method, not a software installer. The actual building is done by your own AI assistant. Channels, types, and exclusivity rules can all follow your habits. Get a first version running, use it for two days, then let it grow into your shape.
