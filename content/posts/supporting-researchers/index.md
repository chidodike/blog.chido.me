---
date: '2026-12-07T09:00:00+00:00'
draft: false
title: 'Supporting Researchers Without Breaking Science'
cover:
  image: "supporting-researchers-cover.png"
  alt: "A flat navy lab bench with a teal-screened instrument computer, a mint padlock tag hanging from it, and a thin teal line running to a small server shape marked with a tick"
  relative: true
  hiddenInSingle: false
tags: ["ServiceDesk", "Research", "DEX", "Endpoint", "ITSM"]
---

## Thursday, 17:40, before the long run

Picture a lab manager starting a run that will take three days. The instrument is controlled by a PC in the corner, running software the vendor supports on one version of Windows and no other. She checks the settings, leaves the lab and goes home.

At 02:00 the PC installs a patch and restarts, because the standard policy for every Windows device says it should. The run stops. The samples can't be recovered, and the next batch won't arrive for a month.

On Monday she rings the desk. The analyst sees a compliant device with a successful update and nothing wrong. Both of them are right, and the run is still gone.

## Why research machines don't fit the standard

Most of the estate is managed on one assumption: a device is a tool for a person, and it can be restarted, reimaged or replaced without loss. Research breaks that assumption in a few ways.

An instrument PC is part of the instrument. The software may be validated against one operating system version, and a change can mean a recalibration or a call to the vendor. A script on a researcher's workstation may have been running for days. Data sets can be large enough that copying them somewhere takes hours, and sometimes the only copy sits on the machine. Machines are often bought on a grant, so IT first hears of them when someone asks for a network port.

The people are different as well. Collaborators from other institutions need access for a project and then stop needing it. Students and postdocs leave on fixed dates, and their accounts, data and licences leave with them. A shared login on a bench PC is common, because the instrument software was built that way.

## What the standard policy does to them

Each of these is usually a fair control, and each can do damage here:

- A forced restart after patching ends a long run.
- A security agent scanning a folder that receives large files can slow the writes enough to cause errors on the instrument.
- Blocking an unknown executable stops a vendor tool or a researcher's own analysis script.
- Removing local admin rights breaks software that was never written to run without them.

The usual response is for the lab to stop telling IT. The machine goes onto its own switch, gets a different name, and carries on with no patching and no monitoring. That is a worse outcome for security than a managed exception, and the desk now has no idea it exists.

## What the desk needs to know about each machine

Keep a short record per research device, held by IT, that an analyst can read before anyone answers the phone:

- The name of the instrument or project, the lab, and the person responsible.
- What the machine does and what stops if it goes offline.
- The software it depends on and which versions are validated, with the vendor contact.
- Times when it must not restart, and who can say so. Run schedules change, so name a person the analyst can ask.
- Where the data lives, where it is copied to, and when that was last tested.
- What it needs on the network, and what it must never reach.
- Any exception to the standard, with the reason, the date it was agreed and the date it ends.

That is an asset record with a few extra fields. What matters most is the last item, because an exception with no end date turns into the way things are done.

## Exceptions with conditions

A flat "no" tends to send a lab round IT. A deal with conditions is easier to accept. For a machine that can't take the standard policy, the deal might read like this:

1. The device sits on its own network segment, with only the access it needs and no route to the general internet unless the instrument requires it.
2. Patching happens in a window the lab agrees to, and the lab can defer it once for a stated reason.
3. If the operating system is out of vendor support, the exception says so, and the plan for replacing it is written down.
4. Data is copied off the machine on a schedule, and somebody restores a file from the copy at least once.
5. The exception has an expiry date, and a named person reviews it before then.

That keeps the machine visible and gives the lab a say. It also gives the person who audits the estate something to read.

## Accounts, collaborators and leavers

Treat research accounts as a [joiner, mover and leaver](/posts/jml-done-properly/) problem with longer tails. Collaborators should have a sponsor inside the institution, an end date, and access limited to one project. A shared bench login should be replaced where the software allows, and where it doesn't, the log of who used the machine should come from a booking system or a sign-in sheet that somebody keeps.

When a student or postdoc leaves, the question to ask is who now owns their data and their machines. Settle it before their last week, when there is still somebody to ask.

## Who owns this

The gap in most organisations is the person between IT and the labs. Name a research IT liaison. This role belongs in IT, and it can be one person's part-time duty. They hold the register of research devices, run the exception reviews, sit in on the labs' planning meetings and are the person an analyst can hand a ticket to. If that role doesn't exist, the exceptions get made case by case at the desk, with no record.

## Try this

Pick one lab. Walk round with the person who runs it and list every computer attached to an instrument or running long jobs. For each one, write down:

- whether IT knew it existed
- whether it restarts on its own, and when
- where its data is copied, and when anyone last restored from that copy
- who would be rung at 02:00 if it stopped

Count the machines IT didn't know about, then agree an owner for the register and a date for the first review.
