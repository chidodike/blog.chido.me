---
date: '2026-11-23T09:00:00+00:00'
draft: false
title: 'Automation as Empathy'
cover:
  image: "automation-as-empathy-cover.png"
  alt: "A flat desk phone with a small gear beside it, and a speech bubble containing a teal tick and a short line of text"
  relative: true
  hiddenInSingle: false
tags: ["ITSM", "ServiceDesk", "Automation", "DEX", "Communication"]
---

## The email that arrives at 14:02

Picture someone whose printer stopped working on Tuesday morning. They raised a ticket at 09:10. Nothing happened for a day and a half. At 14:02 on Wednesday an email lands in their inbox with the subject line "Your ticket has been resolved".

The printer still doesn't work. Nobody has touched it. The ticket closed itself because it had been waiting for a reply from the user for forty-eight hours, and the reply it was waiting for had been asked for in a message the user never saw.

The desk's dashboard will show that as a closed ticket. The user will see it as the desk telling them something that isn't true. That's the gap this post is about.

## What automation is for

When a desk talks about automation, the conversation usually starts with cost. Fewer touches per ticket, faster closure, a smaller queue. Those are fair aims. They leave out the person on the other end, who experiences each automated step as the desk speaking to them.

An automated message is the desk's voice with nobody checking it before it goes out. If it's late, vague or wrong, the user doesn't blame a rule in the service management tool. They blame the desk.

So the question I'd ask of any automation is who it makes the wait shorter for. If the answer is the analyst, it's probably fine but it isn't empathy. If the answer is the person who raised the ticket, it earns its place.

## Automate the waiting

Most of what frustrates people about IT support is the waiting and the silence. They don't know whether the ticket was seen, whether anyone is working on it, or what they're meant to do next. Those are good things to automate, because a person doesn't need to be involved in telling someone where they stand.

A few places to start:

- Collect the details up front. If a request for a shared mailbox always needs the mailbox name and the business reason, ask for both on the form so nobody has to send a follow-up on day two.
- Send a status change when something actually changes. "Your laptop is built and ready to collect from the second floor" is useful. "Your ticket has been updated" is not.
- Chase approvals on the user's behalf. A request sitting in a manager's queue for three days is the desk's problem to notice, and a reminder to the approver costs nothing.
- Do the mechanical part of a request without a person. Adding someone to a group the policy already says they can join shouldn't wait for a human to click a button.

None of those replace a conversation. They remove the reasons someone would have had to chase.

## Read the words out loud

The wording matters as much as the trigger. Most automated messages are written once, by someone in a hurry, and never read again.

Try one of yours from the user's side. "Your request has been logged and will be actioned in accordance with the applicable SLA" tells the reader nothing they can use. Compare it with "We've got your request. It's with the network team and we expect to update you by 16:00 today." The second one says who has it and when to expect news, in the way an analyst would say it on the phone.

A short checklist for any automated message:

1. Does it say what has happened, in plain words?
2. Does it say what happens next and roughly when?
3. Does it say what the person needs to do, if anything?
4. Is there a way to reach a human from the message itself?

If a message fails the last one, it's a dead end, however polite it sounds.

## Where it goes wrong

Auto-closure is the usual one, and the opening scene is an example. A rule that closes tickets after a set time without a reply makes the numbers look healthy. It is only fair if the user was told clearly, more than once, that the clock was running, and if reopening the ticket takes one reply.

Chatbots and virtual agents that loop are another. If someone has typed "I need to speak to a person" twice, the third response shouldn't be the menu again.

Then there's automation built on bad data. The [joiners, movers and leavers post](/posts/jml-done-properly/) covered this: if the department field is wrong, the workflow gives the wrong access faster. An automated message that says "your account is ready" while the licence is missing is the same fault, and it reaches the user with the desk's name on it.

The last one is ownership. Automations get built for a project and then nobody looks at them. A rule that sends a message to a team that was reorganised last year will keep running for as long as nobody checks. Every automation should have a named owner, and a place the failure shows up when it breaks. A silent failure is worse than a manual process, because at least the manual one has a person who notices.

## Keep a way out

Whatever you automate, the person should be able to step out of it. That can be as small as a line at the bottom of each message with a phone number or a reply address that reaches a human. It can also be a rule that anything raised by someone in a role you've decided is high priority skips the automated path altogether.

The point of letting automation handle the routine is to leave analysts more time for the tickets that need judgement and a bit of patience. If automation is used to push people away from the analysts, it has been aimed at the wrong target.

## Try this

Pull every automated message your desk sends in a typical week. That means ticket acknowledgements, status changes, approval requests, reminders and closure notices. Print them or paste them into one document.

Read each one as if you were the recipient, on a day when something has gone wrong for you. Mark the ones that tell you nothing, the ones that make a promise you doubt the desk can keep, and the ones with no way to reach a person.

Then take the three worst and give each a named owner and a date to rewrite it. Start with the closure notice, because that's the message people remember.
