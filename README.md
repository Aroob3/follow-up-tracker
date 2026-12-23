# Site Meeting Follow-Up Tracker

A small web app that turns pasted meeting notes or emails into a checklist of follow-ups, each with an owner, a due date and a status.

**Live demo:** https://aroob3.github.io/follow-up-tracker/

## What it does
- Finds action items in pasted text (for example "Sara will send the drawings by Friday").
- Picks out the owner, including roles such as "The electrician needs to...".
- Reads due dates such as "by Friday", "tomorrow", "next week", "18 Dec" or "2026-12-30".
- Flags overdue and due-soon items. Owners and dates can be edited.
- Saves data in the browser only. Nothing is sent to a server.

## How it works
Everything is in one file, `index.html`. The rules that find owners and dates are plain JavaScript, in the block between `PARSER START` and `PARSER END`. They are rule-based, so some notes will be missed or misread. A next step would be to have an AI model read the notes instead.

## Run it
Open `index.html` in a browser. No install is needed.

Built with HTML, CSS and JavaScript, with help from AI coding tools.
