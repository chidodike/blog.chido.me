---
date: '2026-11-30T09:00:00+00:00'
draft: false
title: 'Meeting Rooms Are the New Desktops'
cover:
  image: "meeting-rooms-new-desktops-cover.png"
  alt: "A flat meeting room table in navy with a wall display above it showing a teal tick, a small camera and microphone on a thin line, and a mint label on the door marked with a room number"
  relative: true
  hiddenInSingle: false
tags: ["ServiceDesk", "MeetingRooms", "DEX", "WorkplaceTechnology", "ITSM"]
---

## 08:58 in Meeting Room 4

Picture a team leader walking into a meeting room two minutes before a client call. Nine people are due. The display shows a blue splash screen and a spinning circle. The microphone panel has a red light on it. One person is already dialling in from a laptop, another is hunting for an HDMI cable, and the team leader is wondering who to ring.

The desk gets the call at 08:59. The analyst asks which room. Then asks what equipment is in it. Nobody in the room knows. The call starts nine minutes late, on a laptop speaker passed around the table.

Nothing about that is unusual. Behind the screen and the speakers, that room is a small set of computers. In many offices nobody has patched or checked them since the installer left.

## A small estate with no owner

A modern meeting room has a compute unit, a touch panel, a camera, microphones, one or two displays, often a wireless sharing tool and sometimes a booking panel outside the door. Several of those have their own firmware, their own account and their own network connection. Put twenty rooms together and you have a device estate.

A laptop has a named owner, an asset record, a patch schedule, a compliance state and a replacement date. A room often has an installer's invoice and a sticker on the cabinet.

The usage is different too. A laptop is used by one person who can restart it in private. A room is used by a dozen people in a day, usually against the clock, and often with a visitor watching. When it fails, everybody sees it.

## Why rooms get missed

A few things tend to happen in the same order:

- The room was bought through a facilities or AV project, so IT never saw a purchase request.
- A contractor installed it and left once the first call worked.
- Afterwards it sat between three teams: workplace, network and collaboration. Each assumed one of the others held the details.
- Nobody reports a fault until it costs a meeting, and by then people have worked around it with a laptop and a phone.

That last point is why the desk's numbers can look healthy while the rooms are poor. When users stop trusting a room, they stop booking it, and no ticket is ever raised.

## What the desk needs on one page

For each room, the analyst should be able to find these without ringing anyone:

- Room name, floor and capacity.
- What type of room it is, so priority is clear. A boardroom and a four-person huddle space do not need the same response.
- Make, model, serial number, firmware version and install date of each device.
- The account the room signs in with, who owns it, and whether its password or certificate expires. A room account that lapses without anyone watching it will take the room down on a day nobody chose.
- The network connection it uses and what it needs to reach.
- The support contract or vendor contact, and the date it ends.

That is an asset record, the same one you keep for laptops. The only thing missing is somebody deciding that rooms count.

## Treat the room like an endpoint

Most of what works for laptops works here with small changes:

1. **Patch on a schedule.** Pick one low-stakes room as the first ring and update it ahead of the others. Do the boardroom last, and not on the morning of a board meeting.
2. **Check before people arrive.** If your room platform reports device health, have the desk look at it at 07:30, when a fault can still be fixed quietly. At 08:55 the same fault means a delayed meeting and a call to the desk.
3. **Standardise.** Two or three room designs, laid out the same way, mean an analyst can talk someone through a fix over the phone without having to picture the room.
4. **Keep a spare for the part that fails most.** Your own tickets will tell you which part that is. Guessing is how you end up with a cupboard of the wrong cables.
5. **Retire on purpose.** Put a replacement date on each room, the same as a laptop, so ageing equipment shows up in a budget line before it shows up in a complaint.

## Support in the room

Someone standing in front of a failing display needs a number on the wall that reaches a person who can see the room. A portal login is a poor fit for that moment.

Put a small card in every room with the room name, the support number and three steps to try first. The room name matters most, because it is the first thing the analyst will ask for and the one thing people forget under pressure.

Agree a fallback as well. If the room can't be fixed in five minutes, where does the meeting move to, and what goes with it? A nearby room, a laptop and a speakerphone kept at the desk, a dial-in on a phone. Decide that now, so nobody invents it at 08:59.

## One named owner

In most offices a meeting room is split between facilities, the network team and the AV vendor, and none of them holds the full picture. When it breaks, each one waits for another to act. Name one owner for the whole estate, someone in IT who holds the list, sees the weekly health report and decides what gets replaced. Facilities and the AV vendor stay on the contact list, with their roles written down. If the owner changes, the list is handed over with them.

Then give that owner a short, honest brief: every room on one list, every device with a firmware date, every account with an owner, and a reachable number on the wall.

## Try this

Pick ten rooms, and answer these for each one without asking anyone outside IT:

- Is it on a list that IT holds?
- Which devices are in it, and when were they last updated?
- Who owns the room account, and when does its password or certificate expire?
- What does a user ring when it fails?

Count the blanks. Then, for one week, check those ten rooms at 07:30 and write down what you find before anyone arrives.

Hand the blank list to the estate owner with a date to complete it. The blanks are your backlog, and the 07:30 findings will tell you which to fix first.
