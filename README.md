# Automated appointment rescheduling AI: can an agent really move a booking end to end, and what does it cost? (CloseBot's plans, four integration paths, and the checks most demos skip)

Automated appointment rescheduling AI can complete the whole loop without a human, but only when it can do four things inside one conversation: confirm who it is talking to, read live availability from the system your front desk actually uses, write the new slot back into that same system, and hand the call to a person with the context attached when a policy or a clinical question blocks it. A large multi-site health system running Tucuvi's voice agent did exactly that and logged 868,000+ autonomous calls in its first year, with the share of calls it resolved unaided climbing from 64% at launch to a sustained 77% across twelve months.

What follows is the part that decides whether you get anywhere near those numbers: what CloseBot meters and what its three plans include, which of the four common integration paths you are already on, the six steps a rescheduling flow has to finish before it is allowed to touch a calendar, and the cases where a person at the front desk is still the cheaper option.

## Quick pick: which CloseBot plan to start on

> Most readers running a single clinic or service business should open the **Free plan** (100 messages a month included, $0.08 per message beyond that) and build one rescheduling job flow before paying anything. Move up to **Business** once you clear 100 messages a month and want a fixed monthly ceiling. Agencies reselling agents to clients should go straight to **Agency**, which bills per message at a rate you mark up. 👉 [See CloseBot's current plans and message rates](https://closebot.com/plans?fpr=li87)

CloseBot does not publish one flat monthly number for Business, because the monthly price moves with the message ceiling you choose. That is a real difference from tools that quote a single seat price, and it means your first job is estimating message volume, not comparing headline figures.

## CloseBot's plans side by side

| Plan | Who it fits | Messages included | Cost past the ceiling | Get started |
| --- | --- | --- | --- | --- |
| **Free** | One location testing a flow before committing | 100 per month | $0.08 per message, pay as you go | [Create a free CloseBot account](https://app.closebot.com/a?fpr=li87) |
| **Business** | A single business running its own agents | 500 per month, ceiling can be raised monthly | Overage at 2x the per-message rate, drawn from your wallet | [Compare Business and Agency plans](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies building done-for-you agents and reselling them | Billed per message, no fixed allowance | $0.012 per message on the plans page, re-billable at your own markup | [Open the Agency plan signup](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Three details sit outside that table and change what you actually pay:

- **The Agency per-message rate is quoted two ways.** CloseBot's plans page lists $0.012 per message that agencies re-bill to clients; its help documentation lists $0.006. Confirm the current rate on the account you open before you build a markup into a client contract.
- **Message counting is not always one-to-one.** CloseBot treats one message as one segment, except on Agent Node flows with many tools or long instructions, where usage is billed as token costs instead. A tool-heavy rescheduling agent can cost more per conversation than the segment count suggests.
- **Model tokens may or may not be on your bill.** CloseBot's help docs state that V2 requires your own API keys from providers such as Anthropic and OpenAI and does not cover those costs; the plans page states that bring-your-own-key is not permitted for security reasons. Ask which applies before you model total spend.

Knowledge library storage comes with 1MB included. Extra storage is sold as an add-on from $0.10 to $3.00 per MB per month, priced lower the more you buy. The agency tier advertises unlimited team seats, a white-label client portal and full re-billing of costs, and CloseBot lists native integrations with HubSpot and HighLevel. Its plans page also claims more than a million appointments booked across industries, which is a company figure rather than an audited one.

## The six steps an automated rescheduling agent has to finish

A demo that offers "a different time next week" is doing step three of six. Each step below has a failure mode you can test for before signing anything.

**1. Verify identity before showing the appointment.** Powervox's dental receptionist confirms the caller's name and date of birth, then looks up upcoming appointments in the practice management system. Without this, the agent is reading out someone else's schedule.

**2. Read live availability, not a cached list.** VOICO queries the calendar for free slots at the moment of the request. Powervox queries the PMS in real time. An agent working from a nightly sync will offer slots that are already gone.

**3. Apply your locked window and ask a second time.** If a patient tries to move an appointment inside the practice's notice window, Powervox states the policy and any associated fee, then explicitly asks whether they still want to proceed. It does not collect the fee; it records the consent and flags the conversation so the billing team can review it. This is the step most likely to be missing from a cheap build, and the most expensive to skip: without a configured 24 or 48 hour window, patients reschedule at the last minute repeatedly and your daily production target absorbs the damage.

**4. Protect against conflicts and dead slots.** HighLevel's Conversation AI will not move an appointment into a slot that collides with another appointment the same contact already holds, and it does not offer cancellation or rescheduling for appointments that have already started. If the requested time has passed, it says so and offers the next available slot. Those three guards cost nothing to configure and prevent most of the mess an unguarded bot creates.

**5. Write the change into the system of record.** Powervox writes the moved block directly into Open Dental, Dentrix, Dentrix Ascend or Eaglesoft and labels the conversation "Rescheduled" for audit. If the last step of your flow is a task telling the front desk to update the calendar by hand, you have automated the conversation and kept the work.

**6. Notify the patient, then hand off with context.** In HighLevel, changing an appointment and messaging the patient are separate: email, SMS, WhatsApp and in-app notifications have to be configured on the calendar or in an automation, and they do not fire by default. When the agent cannot finish, the transfer should carry the transcript. Tucuvi's agent passes an unresolved call to a human with the context already in hand, and Hello Patient forwards the conversation to the practice team so they start from what the patient was trying to do.

Where CloseBot sits in this list matters. Conversational rescheduling is **off by default**; you enable it in Job Flow Settings under Important Business Info. Once it is on, the agent can reschedule any appointment it finds for the contact, including ones it never booked itself, which is broader than several competing tools that only manage their own bookings. The booking action targets a calendar you select by name or ID inside a connected source, and you can attach a tag when a booking fails so a human picks it up. Steps one through five therefore depend on the source and calendar you connect, and step six on how your CRM routes conversations.

👉 [Start on the Free plan and test one rescheduling flow](https://app.closebot.com/a?fpr=li87)

## Which integration path are you actually on?

The connection method drives your setup cost and your maintenance burden more than the AI model does. Four patterns show up repeatedly, and CloseBot adds a fifth.

| Path | How it connects | What it costs you later |
| --- | --- | --- |
| **Contact-center agent** | Tucuvi joined an existing Genesys Cloud queue through AudioHook as another agent, with no system migration | Tied to your telephony stack; every change goes through the contact center |
| **Calendar-native** | VOICO works on Google Calendar, Microsoft 365, Cal.com and Calendly | Fine for service businesses; a clinic's visit types and provider durations live outside the calendar |
| **PMS write-back** | Powervox writes into four dental practice management systems directly | Deepest integration, shortest list of supported systems |
| **Sits on your existing schedule** | Hello Patient books into the schedule the front desk already opens, integrating with EHR, practice management and CRM systems | Setup sits with the vendor; you still map your own scheduling rules |
| **Conversation layer in your CRM** | CloseBot connects a source (a HighLevel sub-account over OAuth, HubSpot natively) and books to a calendar inside it | The meter is messages, so long SMS threads cost more than short ones |

None of these is the right answer in general. A dental practice on Dentrix needs the third. A multi-site health system with a Genesys queue needs the first. A service business running on HighLevel can start with the fifth this afternoon and see whether the flow holds up.

## What automated rescheduling is worth, and what the numbers do not say

Two published cases give you a realistic range, and both come with a scope you have to respect.

Tucuvi's health system client, in its first year of production: 868,000+ calls handled autonomously, 123,000+ staff hours freed, the equivalent of 77 full-time staff moved to other work, 100% of network rescheduling centralized, and $11.6 million in estimated capacity gain. The first month processed 54,000 calls, four times the projected volume. That is one health system, one deployment, first-year figures.

Carbon Health, across 81 urgent care and primary care clinics: the after-hours agent answered 100% of inbound calls with zero missed, and 40% of patients who received a booking link by text booked an appointment. Those links produced more than 10,000 appointments a year before EHR integration was even in place. That 40% measures text-to-booking conversion, not autonomous resolution, so it does not compare with Tucuvi's 77%.

Neither figure transfers to a three-provider clinic. Vendor pages that promise a 60% cut in no-shows without stating how they measured it are marketing, not evidence, and you should treat them that way when they appear in a pitch deck.

## How to ask for pricing when nobody publishes it

CloseBot publishes message rates and allowances but scales Business pricing to your ceiling. Hello Patient prices to the practice and states plainly that there is no single sticker number. VOICO and HighLevel did not show public pricing in the material reviewed here. You will be comparing quotes, so compare the units:

- **What is the meter?** Messages, conversations, calls, or minutes. A 40-message SMS thread and a 90-second phone call are priced on different scales, and the cheaper headline rate often sits on the unit you use least.
- **What happens past the allowance?** CloseBot charges overage at 2x from a wallet; ask every vendor for the overage rate and whether it is automatic or requires approval.
- **Are SMS and telephony fees included?** They usually are not, and they are per-message costs you carry on top of the subscription.
- **How many calendars, sources or locations are covered?** Multi-site operators get surprised here.
- **What is the annual discount, and what does renewal cost?** First-period pricing is not renewal pricing.
- **What does exit look like?** Ask who owns the job flows and prompts, and whether the agent keeps working if you stop paying.

## Who should not buy this yet

If your business reschedules a handful of appointments a week and runs on one calendar, a person with the calendar open is faster and cheaper than any integration. If you have no system the agent can write into, you are buying a conversation and keeping the data entry. If your scheduling decisions require clinical judgment, keep them with a human: Hello Patient's agent never gives medical advice and routes clinical questions to the clinical team, and you can restrict the agent to high-volume routine visits and leave complex consults to staff.

The middle case, where the phone rings during lunch, after close and on Monday mornings, is where these tools earn their cost.

## FAQ

**Will the agent double-book someone?** Not if it writes directly into the source system. Powervox writes the moved block straight into the practice management calendar, and HighLevel blocks moves that would collide with another appointment for the same contact. The risk appears when the agent books into a secondary calendar and a human reconciles it later.

**A patient wants to move their appointment to two hours from now. What happens?** With a locked window configured, Powervox states the policy and any fee and asks whether they want to proceed, or blocks the automated move and refers the caller to a team member depending on your settings. HighLevel will not offer cancellation or rescheduling for an appointment that has already started.

**Can I let the agent reschedule but not cancel?** Yes on both platforms. CloseBot's rescheduling is a separate setting you enable in Job Flow Settings, and HighLevel gives cancellation and rescheduling independent switches. HighLevel's setup has one caveat: if the feature has to be activated through Labs in your account, that Labs activation cannot be reversed, though the in-bot switches can be turned off at any time.

**Does the agent only manage appointments it booked?** No. Once conversational rescheduling is enabled in CloseBot, the agent can reschedule any appointment it finds for that contact, including ones booked by your staff. That is convenient and worth a deliberate decision if you run multiple locations with separate booking rules.

**What about compliance?** It depends on your market. VOICO is GDPR-compliant, hosted in Germany, includes a data processing agreement and does not use call data for model training. Hello Patient is HIPAA-compliant and SOC 2 Type 2 certified with a BAA on every account. Those are different regimes and not interchangeable; ask CloseBot directly what applies to the account you are opening rather than assuming.

## Pick by situation

If you are testing whether a rescheduling agent works at all, take CloseBot's Free plan, build one flow against one calendar, and watch what the agent does with a same-day request and a wrong date of birth. If you run a single business with steady inbound volume, Business with a ceiling set slightly above your measured monthly messages is the sane configuration, and the 2x overage rate means you should set the ceiling deliberately rather than let the wallet absorb surprises. If you sell agents to clients, Agency's per-message billing with your own markup is the only tier built for that.

Two things to confirm before you pay: the current Agency per-message rate, since CloseBot's page and its documentation disagree, and whether model provider tokens land on your bill or CloseBot's.

👉 [Compare CloseBot's Free, Business and Agency plans](https://closebot.com/plans?fpr=li87)
