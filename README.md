# Mastermind

A personal work hub I built with Claude to keep tasks, files, meetings and client context in one place, while working across several client accounts.

**[Try the demo](https://rc3s.github.io/mastermind-demo/)**. Everything in it is invented. Your changes stay in your own browser, and **Reset** puts the sample data back.

![Home page: today's tasks beside a list of items waiting to be sorted](screenshots/1-home.png)

## What it does

| Part | What it is for |
| --- | --- |
| **Home** | Today's work, plus **To sort**: a review list for anything Claude brought in. Suggestions wait for a yes. |
| **Workstream pages** | Status, next step, tasks, files and meetings for one piece of work |
| **Experts** | A short brief per account: decisions, open questions and what changed |
| **Library** | Every open task, saved file and meeting, with search |
| **Settings** | Themes, prompts, scheduled scans and a dev log for the tool itself |

| | |
| --- | --- |
| ![A workstream page](screenshots/2-workstream.png) | ![An account brief](screenshots/6-expert-brief.png) |
| ![The list of things to sort](screenshots/3-approval-queue.png) | ![The library](screenshots/7-library.png) |

## How it works

The real version runs as a page inside Claude. Claude chats read and write the same database, so finished work shows up without retyping it, and connected apps (Slack, Drive, Calendar) feed suggestions.

This demo is the same page with that connection swapped out:

- `index.html` is the hub.
- `demo.js` stands in for the database, using your browser's storage and invented records.
- Claude features and connected apps are switched off, so buttons such as **Update the board** and **Scan now** do nothing here.

## What I learned from version 1

- **The open task list did most of the work.** The next version makes it the front door.
- **I look for files by what they were for and what is in them**, not by who made them or their type.
- **A system only helps if it is used.** Starting something should be almost free, with gentle checks when the work is finished.
- **It is easy to collect too much.** Keep the conclusion and a link, not the source.

## Where version 2 is headed

This is a design direction, not a build yet.

| Place | What you do there |
| --- | --- |
| **Tasks** (front door) | Do the work, with today's plan at the top |
| **Context** (was Experts) | See where things stand and the next step |
| **Library** | Find any file or meeting, searching by meaning first |
| **History** | Look back at activity and recent files |
| **Behind the gear** | Shape the system itself |

Two rules shape it:

1. **You choose what comes in.** By default Claude looks when asked and you decide what to keep.
2. **Guesses are marked and wait for you.** Claude never makes up a deadline, a priority or who asked.
