<h1 align="center">Horizon</h1>

<p align="center"><img src="images/app-icon.png" width="96" alt="Horizon blue black-hole icon with a glowing checkmark"></p>

<p align="center"><strong>A to-do app with an AI secretary that knows your day.</strong></p>

<p align="center">Your tasks, goals, habits, and Apple Calendar in one calm Mac app, plus a secretary that reads them, tells you what to do first, files what you jot down, and nudges you before things slip. It runs on <strong>your own</strong> Claude Code or Codex, with your own subscription.</p>

<p align="center">
  <a href="https://github.com/ThinkingL1kePhilosophist/Horizon-Releases/releases/download/v0.6.1/Horizon-0.6.1-macOS-universal.zip"><strong>Download for Mac</strong></a> |
  <a href="#meet-your-secretary">The secretary</a> |
  <a href="#set-it-up-in-two-minutes">Set up AI</a> |
  <a href="#the-planner-underneath">Planner features</a> |
  <a href="PRIVACY.md">Privacy</a> |
  <a href="README.zh-CN.md">中文说明</a>
</p>

<p align="center"><img src="images/secretary-chat-en.jpg" width="900" alt="Asking the secretary what to focus on this evening; it answers from the day's tasks, deadlines, and habits, with a button to add a task to My Day"></p>

<p align="center"><sub>A real answer from the secretary (Claude Code, Sonnet) about invented sample tasks.</sub></p>

---

## Meet Your Secretary

Most to-do apps hold your list. Horizon's secretary **reads it, together with your calendar, habits, and goals, and helps you act on it**.

| | What it does for you |
| --- | --- |
| **“What should I do first?”** | Ask in plain words. It answers from your actual tasks, deadlines, time blocks, streaks, and calendar, and suggests one clear order. Answers come as cards with buttons (add to My Day, set a reminder, move to a list, mark done) that change nothing until you click. You can send screenshots too. |
| **Understands each task** | **Look at this** in a task reads its notes, steps, and attachments (PDFs, images, links), then tells you how important it is and why, the real deadline and requirements with where it found them, the next step, and steps when the task needs a plan. |
| **Speaks up before things slip** | A morning brief, a reminder when something important is close, a question when a task looks stuck, a word of encouragement on a long streak. You set how often (never to up to 6 a day), quiet hours, and tone; it decides what's worth saying. If it said it would keep an eye on something, it reminds you. |
| **Files what you jot down** | Press ⌃⌥N anywhere and type, or hold ⌃⌥V and speak. It's saved as a task at once, then the secretary files it: a task with the right date and category, an item on a list, a new goal, or something to remember about you. Bring along the selected text, mail, or web page from the app you're in. |
| **Remembers and learns** | It keeps short memories about you (your term, your routine, how you like things) and builds on your “About me”. Thumbs up or down on any message; every three days it rewrites a short set of working rules from your feedback, which you can read and edit. |
| **Sorts the pile** | In All Tasks grouped by category, **Sort with Secretary** puts tasks into categories such as homework, exams, meetings, applications. |

**It suggests; you decide.** Nothing in your list changes without your click, except filing quick captures, which you can turn off.

## Set It Up in Two Minutes

Horizon has **no AI service of its own, no API keys, and no AI subscription to buy from us.** The secretary uses one of these tools, installed and signed in on your Mac by you:

| Tool | Account it uses | Install (in Terminal) | Sign in |
| --- | --- | --- | --- |
| [Claude Code](https://github.com/anthropics/claude-code) | A Claude plan that includes Claude Code | `brew install --cask claude-code` | `claude auth login` |
| [Codex](https://github.com/openai/codex) | A ChatGPT plan that includes Codex | `brew install --cask codex` | `codex login` |

Then click the person icon at the top right of Horizon (or open **Settings → Secretary**), choose **Turn On**, pick the tool and model, and click **Test**. Horizon shows whether each tool is installed and signed in. Requests count against your own plan's usage; Horizon never sees your sign-in. Turn on **Open Horizon at login** so the secretary can reach you without you opening the app first.

The secretary is **off until you turn it on**, and everything else in Horizon works without it.

**What leaves your Mac:** while the secretary is on, each request sends what that job needs to Anthropic (Claude Code) or OpenAI (Codex) through the tool you chose: the relevant tasks with their notes, steps, and attached text or pictures; your lists, goals, categories, and habits; your Apple Calendar events (if connected) from a year back to two years ahead; your “About me”; the secretary's memories; recent chat messages; one line on your study time (today, this week, and the three things you studied most; see [Study](#study)); and, only when you ask about your days or write a look back, the journal pages that question needs (see [Journal](#journal)). Their terms and privacy policies apply. Horizon runs the tool with its own tools, plug-ins (MCP servers), and saved sessions turned off. Turn the secretary off at any time and nothing more is sent. Details: [Privacy](PRIVACY.md).

**Already live in Claude Code or Codex?** Settings → Secretary → **Add to Claude Code / Add to Codex** lets those tools, when *you* use them in Terminal, look at your Horizon tasks and make the changes you ask for.

## Journal

A page for each day, kept apart from your tasks: you write, Horizon doesn't fill it in.

- **Write freely** with bold, italic, underline, strikethrough and text sizes, using the Mac's own shortcuts (⌘B, ⌘I, ⌘U, ⇧⌘X, ⌘+ / ⌘−). Saved as you type.
- **Mark the day** with one tap in the circle beside the date: how it went (done, halfway, missed, and five arrows from way up to way down), feelings (24 emoji), what the day held, and moments. Marks draw themselves in.
- **See the month:** a dot under every day you wrote (or its mark), click to open it.
- **Look back** at a week or a month: each day's mark in a row, days written, the marks that came up most, and, if you ask, a short look back from the secretary.
- **Ask the secretary about your days** in the chat (“how was last week?”, “when did I last go to the library?”). It reads only the pages that question needs, and you can stop it from reading the journal at all, right from the journal's own settings.
- **Write your way:** pick a text size once and new pages start in it; set the line spacing (1.0–2.0) once for every page.
- **Take it with you:** export all days, this year, or this month as a **PDF** that reads like a printed diary (dates, marks, sizes and styles kept) or as **Markdown**, plain text that opens anywhere.

<p align="center"><img src="images/journal-en.jpg" width="900" alt="A journal page with a getting-better mark, bold text, and the week's look back with the secretary's short summary"></p>

<details>
<summary>All the marks</summary>

<p align="center"><img src="images/journal-marks-en.jpg" width="760" alt="The mark picker: how it went, feelings, what the day held, and moments"></p>

</details>

## Study

A timer for focused study, tied to your tasks.

- **Count down or count up.** Start from the Study page or from any task (“Start Studying”). Switch either way mid-stretch: counting up keeps what you've done; counting down asks how long (hours and minutes) and keeps the total.
- **A ring that tells the time at a glance.** Each hour counting up is a lap in its own color, laid over the lap before. A floating timer stays on top of other windows if you lock it.
- **Breaks that call you back:** a break length of your own; when it's over, the Dock icon bounces once or until you're back.
- **Stays honest:** pauses on its own when the screen locks, the Mac sleeps, or you've been away a while (you choose how long).
- **A daily goal and a streak**, a month calendar shaded by time studied, and a mark for how each stretch felt.
- **Tasks stay where they belong:** a task without a date isn't added to My Day just because you studied it, and “Decide Later” after a stretch leaves it as it was.

<p align="center"><img src="images/study-en.jpg" width="900" alt="The Study page counting up on a task: the second lap of the ring in rose over the first in blue, with Break, Pause, End and Count Down, and the month's study calendar below"></p>

**In Review**, page back through weeks and months: point at a day to see what you finished, and at a study bar to see how long you studied (and on what, by the week), with the change on the period before.

## The Planner Underneath

The secretary works on top of a complete, fast, native to-do app that is pleasant on its own.

<p align="center"><img src="images/my-day-en.jpg" width="900" alt="My Day with a countdown, scheduled tasks, timed habits, and suggestions for today"></p>

| Feature | What you can do |
| --- | --- |
| My Day | Today's calendar events at the top in time order (foldable); below them, tasks you picked, tasks due or scheduled today, and timed habits. A countdown shows the next important deadlines, and suggestions bring back tasks that have gone quiet. |
| Goals | Long-term goals with optional short-term goals and deadlines; progress rolls up from tasks. Link tasks and habits to them. |
| Tasks | Steps, notes with pasted screenshots and files, due dates, importance, a list, a category, a calendar time block, repeats, and reminders. |
| Quick capture | ⌃⌥N in any app. “Tomorrow 3pm call Alex !”, “every mon and thu gym”, or “每周一三五晚上8点 跑步 @运动”: dates, times, repeats, importance, `#goal`, and `@list` are recognized as you type. |
| Voice capture | ⌃⌥V. Each shortcut can be a tap or a hold, so one key combination can do both: tap to type, hold to talk. |
| Review | Any week or month, paging back: what you finished each day (point at a day for the list), study time by day with the change on the period before, categories, goals (finished ones only in the period they were finished), and habit check-ins. Empty parts stay out of the way. |
| Lists and categories | Your own lists (Groceries, Homework…). Group All Tasks by due date or category and drag everything into your own order. |
| Habits | Daily, on certain weekdays, or N times a week, with streaks and an optional set time. |
| Calendar | Day, week, and month views; drag tasks onto the grid to schedule them. Two-way sync with a “Horizon” calendar in Apple Calendar (optional). |
| Search and Undo | ⌘F finds tasks, goals, habits, lists, and calendar events; ⌘Z takes back deletes, completions, moves, and check-ins. |
| Backups and updates | An automatic backup plus one copy for each of the last 7 days; JSON export. Signed in-app updates. |
| Journal | A page a day with formatting and marks, a month view, week or month look backs, and PDF or Markdown export (see [Journal](#journal)). |
| Study | Count down or up on a task, breaks, a floating timer, auto-pause, a daily goal and streak (see [Study](#study)). |
| Comfort | English or Chinese, dates as words or dates, text size 85–150%, full keyboard navigation in task lists. |

<p align="center"><img src="images/review-en.jpg" width="900" alt="Review for this week: tasks done each day, study time each day with the change on last week, and the summary cards"></p>

<details>
<summary>More screenshots: task panel, search, goals, month calendar, habits, the secretary before it's turned on</summary>

<p align="center"><img src="images/secretary-en.jpg" width="900" alt="The secretary panel before it is turned on, explaining that it uses your own Claude Code or Codex"></p>

<p align="center"><img src="images/task-en.jpg" width="900" alt="A task that repeats weekly, with a reminder 30 minutes before it starts"></p>

<p align="center"><img src="images/search-en.jpg" width="900" alt="Search results grouped into goals, habits, and tasks, with the matching word marked"></p>

<p align="center"><img src="images/goal-en.jpg" width="900" alt="A short-term goal with its habit, tasks, and progress ring"></p>

<p align="center"><img src="images/goals-en.jpg" width="900" alt="Goals overview with long-term goals and their short-term goals"></p>

<p align="center"><img src="images/calendar-en.jpg" width="900" alt="Month calendar with tasks and the unscheduled task tray"></p>

<p align="center"><img src="images/habits-en.jpg" width="900" alt="Habits with weekly check-in dots and streaks"></p>

</details>

All screenshots use invented, in-memory sample data with Apple Calendar turned off; they contain no personal data. The secretary chat and the journal look back are real answers to that sample data. The Study and Review screenshots are from 0.6.0; the task panel, search, goals, calendar, and habits screenshots come from 0.3.0 and look the same today.

## Install

**0.6.1 preview · macOS 15 or later · Universal (Apple silicon + Intel) · free for personal use.**

1. Download [Horizon-0.6.1-macOS-universal.zip](https://github.com/ThinkingL1kePhilosophist/Horizon-Releases/releases/download/v0.6.1/Horizon-0.6.1-macOS-universal.zip) from the [latest release](https://github.com/ThinkingL1kePhilosophist/Horizon-Releases/releases/latest). GitHub's “Source code” archives are documentation, not the app.
2. Unzip it and move `Horizon.app` into Applications (in-app updates need it there).
3. Open it. Horizon is ad-hoc signed, without Developer ID or Apple notarization, so macOS may block the first launch. If you trust the download, use only the manual exception in [Apple's instructions](https://support.apple.com/en-us/102445). If macOS says the app is damaged or will harm your computer, stop and report it. Do not disable system security checks.
4. Horizon asks once for notifications (reminders). Calendar, microphone, and reading other apps' selections are asked for only when you first use them. All optional.

**Updating:** from 0.4.0 on, click **Update to …** at the bottom of the sidebar. From 0.3.0 or earlier: quit, replace the app, open; your data is copied out of the old sandbox folder on first launch. Check downloads against `SHA256SUMS.txt` (it checks the file, not the publisher). The Apple silicon build has been checked on the development Mac; Intel Macs, older macOS, and a clean-Mac first install are untested. See [Installation](INSTALL.md) and [Validation](VALIDATION.md).

## Keyboard

| Action | Shortcut |
| --- | --- |
| Quick capture / voice capture from any app | `⌃⌥N` / `⌃⌥V` (changeable, tap or hold) |
| Add a task in the current list | `⌘N` |
| New goal / new list | `⇧⌘N` / `⇧⌘L` |
| Search, Undo, Redo | `⌘F`, `⌘Z`, `⇧⌘Z` |
| Back / Forward between lists | `⌘[` / `⌘]` |
| Sidebar lists in order | `⌘1` … `⌘8` |
| Selected task: complete / My Day / important / delete | `⌘D` / `⌘T` / `⌘I` / `⌘⌫` |
| In a task list | `↑` `↓` move, `⇧↑` `⇧↓` pick several, `Space` complete, `Return` open |
| Text size | `⌘+` / `⌘−` / `⌘0` |
| Close the task panel / the secretary | `Esc` or click empty space / click empty space |

## Your Data Stays on Your Mac

Tasks, goals, habits, attachments, the secretary's chat and memories, and backups are stored locally in `~/Library/Application Support/Horizon/`. There is no Horizon account, advertising, analytics, or cloud sync. Horizon itself only contacts GitHub, to check for updates once a day (switchable) and download one you choose. Data leaves your Mac only through features you turn on: the AI secretary (through your own tool, to Anthropic or OpenAI), Apple Calendar (synced by your calendar provider), and voice capture when your language can't be recognized on the Mac (Apple's speech service). See [Privacy](PRIVACY.md) and [Security](SECURITY.md).

## Limits and Feedback

Horizon is a preview for one Mac: no iPhone app, sync between Macs, Apple Reminders integration, or collaboration. The secretary can only write while Horizon is running, is only as good as the model you pick, and can be wrong. Date recognition follows simple rules and shows what it understood before adding.

For [bug reports and ideas](https://github.com/ThinkingL1kePhilosophist/Horizon-Releases/issues/new/choose), include your app version, macOS version, and steps using invented content. Issues are public: never attach real tasks, calendar details, chat transcripts, backups, or personal screenshots. See [Security](SECURITY.md) for vulnerabilities and [Changelog](CHANGELOG.md) for what's new.

## Terms

**Free for personal, non-commercial use only.** Selling Horizon, charging for it, redistributing it (including modified or renamed copies), or using it in any paid product or service is not permitted without written permission. The source code is private and no open-source license is granted. Full terms: [Usage Terms](USAGE.md).
