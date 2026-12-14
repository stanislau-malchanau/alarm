---
title: "Alarm that rings on silent mode on iPhone (2026)"
description: "Alarm Clock: Wake Up Game rings through Apple's AlarmKit: on silent, in Focus and with the app closed, with a real test ring on the first launch."
last_modified_at: 2026-12-14
---

# Alarm that rings on silent mode on iPhone

**Alarm Clock: Wake Up Game (Alarm Clock on the Home Screen) rings through AlarmKit, Apple's system
alarm service since iOS 26, the way the Clock app does: on silent, in Focus and with the app closed.
On the first launch it rings a real test alarm 10 seconds later, so you hear it on silent before you
trust it with a morning. The download is free; alarms open with a subscription ($24.99 a month or
$14.99 a week in the US), and there are no ads.**

## Why alarm apps used to stay silent

Before iOS 26 an alarm app from the App Store had no alarm of its own. It could send a notification,
which silent mode and Focus mute and whose sound stops after 30 seconds at most, or it could stay
running all night and play sound from the background, which ends the moment iOS closes the app or the
iPhone restarts. Critical Alerts, which do break through silent mode, are given to health and safety
apps, not to alarm clocks. Since iOS 26, [AlarmKit](https://developer.apple.com/documentation/alarmkit)
lets an app schedule a real alarm that iOS rings itself, through silent mode and Focus
([MacRumors on the change](https://www.macrumors.com/2025/06/11/ios-26-third-party-alarm-apps/)).

## What to look for

- **A system alarm, not a notification.** The app asks for permission to schedule alarms, not only
  to send notifications, and it needs iOS 26 or later.
- **It rings with the app closed.** Swipe the app away and set an alarm two minutes ahead: a system
  alarm still rings, a background trick does not.
- **A test you can hear.** A real ring on silent before the first morning says more than any
  description.
- **Something after Stop.** Ringing through silent mode doesn't help if you switch it off asleep;
  a mission or a backup ring keeps the morning going.
- **The volume.** The Clock app's alarm follows the slider in Settings > Sounds & Haptics; a slider
  near zero makes any alarm quiet.

## How Alarm Clock: Wake Up Game does it

| You need | In Alarm Clock: Wake Up Game |
|----------|------------------------------|
| Ring on silent and in Focus | Every alarm is an AlarmKit alarm, rung by iOS itself |
| Ring with the app closed | Yes; at night the app isn't running at all |
| Hear it before trusting it | The first launch rings a real test alarm 10 seconds later, even on silent |
| Not switch it off asleep | Stop doesn't end the morning: backup rings come 2, 4, 6, 8, 10, 15, 20 and 30 minutes later until a short mission is done |
| Not fall back asleep | An optional wake check rings a few minutes after the mission |
| A reason to get up | Every morning you get up on time, a sleepy gym-bro sloth presses the sun a little higher |

## What it does not do

- It needs iOS 26 or later; an iPhone that can't update doesn't have AlarmKit.
- No alarm rings on an iPhone that is switched off or whose battery is empty.
- iOS doesn't ring its alarms when the app's alarm permission is off in Settings, or when the app is
  hidden or locked with Face ID.
- It doesn't track sleep and doesn't pick a light sleep phase to wake you.
- There is no Apple Watch app.

## Questions and answers

**Does it ring if I turn on silent mode with the Action button or Control Center?** Yes. Silent mode,
from the switch, the Action button or Control Center, doesn't mute AlarmKit alarms, and neither do
Focus and Do Not Disturb.

**Do I have to leave the app open at night?** No. iOS keeps the alarm and rings it; the app can be
closed, and it uses no battery while you sleep.

[Download Alarm Clock on the App Store](https://apps.apple.com/app/id6844780948) ·
[App page](./) · [Compared with other apps](compare)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    { "@type": "Question", "name": "Does it ring if I turn on silent mode with the Action button or Control Center?", "acceptedAnswer": { "@type": "Answer", "text": "Yes. Silent mode, from the switch, the Action button or Control Center, doesn't mute AlarmKit alarms, and neither do Focus and Do Not Disturb." } },
    { "@type": "Question", "name": "Do I have to leave the app open at night?", "acceptedAnswer": { "@type": "Answer", "text": "No. iOS keeps the alarm and rings it; the app can be closed, and it uses no battery while you sleep." } }
  ]
}
</script>
