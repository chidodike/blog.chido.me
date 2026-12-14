---
date: '2026-12-14T09:00:00+00:00'
draft: false
title: 'Building Under Fire'
cover:
  image: "building-under-fire-cover.png"
  alt: "A flat navy floor plan with one corner crossed out by a thin line, a teal laptop on a small temporary desk, and a mint tag showing a clock and an end date"
  relative: true
  hiddenInSingle: false
tags: ["ServiceDesk", "Crisis", "Identity", "DEX", "ITSM"]
---

## Monday, 07:30, a closed building

Picture a regional office that can't be entered. A burst water main overnight, the building shut by the landlord, sixty people told to stay away until further notice. Some of them took their laptops home on Friday. Others left them in lockers on the second floor.

By 07:45 the desk has forty calls and they are nearly all the same. Where is my laptop? How do I sign in without the office network? My phone is the only way I get my codes and I've just changed it. Can somebody send me the file I was working on?

Leadership wants the team working again by Wednesday. The desk has the usual number of analysts, the usual tools, and no plan for this.

## What breaks first

In a scene like that, the first things to fail are rarely the clever ones. They tend to be:

- Sign-in for people who have changed phone, lost a token or never registered a second method.
- Devices that are physically in a building nobody can enter.
- The printer, the desk phone and the shared drive that only works from a particular site.
- Anything that quietly depended on being inside the office network.

Each of those lands on the desk as an individual ticket. If the desk treats them as individual tickets, it will spend three days answering the same five questions sixty times.

## Settle the order before you pick the tools

When the pressure is on, people reach for whatever is nearest. A sensible order helps, and it should be written down before the day you need it:

1. **Identity.** Can people prove who they are from home, with a method that still works if they've changed phone? Nothing else matters until they can.
2. **A way to talk.** One channel for the affected team, one for the people working on the fix. Keep them apart, or the second one fills with questions.
3. **The work that can't wait.** Ask the business what must run on Wednesday. Payroll, a client deadline, a regulatory filing. Build for that list first.
4. **Everything else.** It waits, and the desk says so plainly.

Most of the pain in a crisis comes from doing the fourth thing first because somebody important asked for it.

## Decide which controls bend

Under pressure, a team will relax controls. If nobody decides which ones in advance, the choice is made ticket by ticket by whoever is tired. Write a short list before you need it.

Controls that can bend for a few days: waiting for a manager's approval on a standard request, using a personal device for a defined set of web apps, a temporary loan laptop that isn't fully built to standard.

Controls that don't: shared accounts, admin passwords sent in chat, an identity check skipped because the caller sounds convincing. A crisis is a good moment for someone to ring the desk pretending to be a stranded colleague, so the check on a reset request stays in place.

Every exception gets a line in one shared record from the first hour: what was relaxed, for whom, who agreed, and when it ends. Without an end date, an emergency exception turns into the way things are done.

## One page, one script, fixed times

The desk can't answer sixty people well if each analyst improvises. Give them one page that says what is known, what isn't, and what to do today, and one script for the first call. When the page changes, everybody sees the change at the same time.

Post updates at fixed times, say 10:00 and 15:00, even when nothing has moved. "No change, next update at 15:00" is a useful message. People stop ringing when they know when the next news is coming.

Put one person on the page and nothing else. If the person updating it is also fixing the problem, the page will be the first thing to slip.

## What you build in a hurry stays

Temporary arrangements last longer than anyone plans. The loan laptops, the borrowed meeting room, the personal phones used for codes, the spreadsheet tracking who has what. Three weeks later they're still in use and nobody remembers who approved them.

Tag every temporary thing with an owner and an expiry the moment it's created. Review the list on day five and again on day thirty. Whatever is still in use at day thirty gets either a proper build or a date to be switched off.

Keep notes as you go too. One person writes down what was done, in what order, with the time. When the building reopens, that log is the start of a plan for the next one.

## Who owns it

Name an incident lead for delivery, with a deputy who can take over after twelve hours. The lead decides the order, approves the bent controls and owns the exceptions list. A third person keeps the log and the status page. The desk manager supports them and doesn't try to hold all three roles at once.

None of this needs to be invented in the crisis. It can be agreed in a quiet week, written on one page and shared with whoever would be rung at 07:30.

## Try this

Take the scene above and ask your own team, this week, what would happen if one of your offices closed tomorrow. Work through these:

- How many people could sign in from home right now with no office network and a changed phone?
- Which devices are physically held on one site, and who holds the keys?
- Which three pieces of work could not stop for a week?
- Which controls would you be willing to bend, and who would decide?

Write the answers on one page. Name the incident lead and the deputy, and put a date in the diary to test the page with a short walk-through.
