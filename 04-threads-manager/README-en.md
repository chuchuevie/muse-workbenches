# Build a Threads Workbench in 2 Minutes (Save Management + Post Search + Creator Material Organization)

You know what — I spent two days trying to build this Threads workbench with Codex and never got it working. Muse built it in two hours. Copy my prompt into Muse and you can have yours in two minutes!

Threads saves have always had the same problem. You can only keep scrolling. Once you've saved a lot, you can never find anything again. It feels useful in the moment. Afterwards, with no folders and no progress tracking, it's as if you never saved it at all.

So I connected Muse to my Threads and had it build me a saves workspace. Here's what it looks like now.

![Saved posts workspace](dashboard-en-saved.jpg)

## What it does

The workspace has two parts.

The first is my saves. 324 posts. AI tips, product recommendations, restaurants, beauty treatments, all sorted into folders. Food has its own folder too, sorted by city. When I want something, I search for it. When I've finished learning something, I check it off and it hides from the main page. I can still find it by searching.

The second is my own posts. I've posted 5,800 times on Threads. Before, finding something I wrote meant relying on memory. And Threads search is so bad you basically can't find anything. Now I can sort by likes or by views. A checkmark here means something different. It means I've already filmed that post as a talking-head video, or I've decided it's not worth reusing. Either way, it gets archived off the main panel.

![My own posts](dashboard-en-my-posts.jpg)

## Why it's worth building

Saving feels great. Finding things later is painful. Threads' built-in search is weak, and the list has no folders. Once it grows, your saves become a warehouse where things go in and never come out.

Sorted saves are different. They become a library you can actually flip through. Want an AI tool? Open the AI folder. Want a line of copy? Open the copy folder. Want to see your best-performing post? Sort by likes.

## How to get it

I wrote the whole method up as a guide. Leave a comment and I'll send it to you.

Or just copy the prompt below and send it to your Muse. It will build your own version. You don't need to understand every detail first. Get a first version running, then adjust it slowly.

```text
Please build me a Threads saves workspace with two parts: my saves, and my own posts.

How to do it:

1. Pull my real Threads saves and my own posts. Don't invent authors, titles, like counts, links, or content. Keep the original link for every post. Put anything you can't read clearly in "To sort".
2. Sort my saves into the default folders below. One main folder per post. If there are subfolders, use the most fitting one. If you're unsure, use "To sort".
3. Sort my own posts into a separate set of 5 categories: Tips, Witty one-liners, Life logs, Rants & observations, Manifestation & mysticism. Posts about a specific person or relationship go in the "Feelings" sub-category under Rants & observations.
4. Build a page that works well on a phone, and actually open it to check it before telling me it's done.

Default folders for saves (use as-is first; I'll ask you to adjust later):
- Learning: knowledge, video/book recommendations, English learning, everyday tips
- AI / AI tools; AI / AI design
- Music
- Copywriting: posts where the text itself is the point
- Creator / Creator methods; Creator / Creator material: material to use when making content (don't overthink copywriting vs. creator material, go by overall feel)
- Feelings: relationships and dating content all goes here
- My life: health, skincare
- Food / Shanghai; Food / Shenzhen; Food / Guangzhou; Food / Other: restaurant recommendations and cooking, sorted by city
- Career & job hunting
- Stickers: image-only, almost no text
- Travel / South Korea, Travel / Japan, Travel / USA, Travel / Thailand, Travel / Other
- Product recommendations
- Side income: side hustles, ways to make money
- To sort: anything you can't judge yet

Categories for my own posts:
- Tips: methods, steps, things you can follow
- Witty one-liners: one-sentence jokes; edgy or large-scale content goes here too
- Life logs: food, travel, everyday life; posts with no text default here
- Rants & observations: general commentary on men or society; posts about a specific person or relationship go in the "Feelings" sub-category under this one
- Manifestation & mysticism: manifestation, tarot, astrology, fortune

Page rules:
- Two tabs at the top: "Saved posts" and "My posts".
- The home page only has a title, a search box, filters, and the post list. No stats cards, no intro paragraph, no time filter, no separate "all folders" grid, no publish date on post cards, no filter-status bar, and the filter bar should not stick to the top while scrolling.
- The search box starts empty. Include search, filter by folder, sorting (newest first for saves; my posts can sort by most views or most likes), an account filter, and "Clear filters", with the "All" entry next to "Clear filters".
- Show folders in a fixed order. Group a parent folder and its subfolders inside one box so the hierarchy is obvious at a glance.
- Each card shows: folder label, author, title, a summary faithful to the original post, like count, "Open original", "Change category", and "Mark done". No publish date.
- "Mark done" means hide, not delete: hidden from the main page, still findable by search, and reversible. In saves, a check means "learned it". In my posts, a check means "already filmed as a talking-head video, or I've decided it's not worth reusing — either way, it gets archived off the main panel".
- Only show view counts for posts with 200 or more likes. For the rest, show views as unknown, never as 0.
- Changes to categories or done status inside the page only apply to the current session at first. Provide "Export changes", "Copy change list", and "Undo all changes". Once I send the changes back to you, save them permanently and confirm.
- Add a SYNC button: when tapped, tell me how to sync new saves and new posts (the page is static, it can't live-sync).
- When I ask you to update later, only add new content incrementally. Don't overwrite categories I've changed or done statuses, and don't create duplicates.

Note: if your assistant can't read my Threads saves or my own posts yet, have it explain exactly where it's stuck first, then follow its instructions to authorize access or provide the content. Don't let it fill the page with fake sample data instead of my real saves.
```

## One thing before you start

This guide shares a method, not a software installer. The actual work of pulling your saves, sorting them, and building the page is done by your own AI assistant. How far it gets depends on how much of your Threads it can access. If it can't pull your saves yet, have it explain exactly where it's stuck instead of filling the page with fake sample data.
