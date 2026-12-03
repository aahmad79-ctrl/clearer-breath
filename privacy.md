# Privacy Policy — Clearer Breath

The public HTML version is [privacy.html](privacy.html). Keep the two in sync if you edit one of them.

**Effective date:** December 2, 2026
**Last updated:** December 2, 2026
**Operator:** NoKnock LLC, a Colorado limited liability company

This policy describes how NoKnock LLC (“we,” “us”) handles information in the Clearer Breath iPhone app and its Apple Watch companion (together, the “App”). Clearer Breath is a wellness tool for guided breathing. It is not a medical device, and it does not diagnose, treat, cure, or prevent any disease or condition.

## 1. A short summary

- The App does not create an account and does not require your name, email, or password to use it. If you choose “Breathe with friends,” you pick a display name for that group.
- There are no third-party analytics, advertising, or crash-reporting SDKs in the App we reviewed.
- If you choose “Breathe with friends,” only a display name, a weekly goal, and day counts go to the people in your group, through a private iCloud share you control. Heart rate and how a session felt are never shared.
- We do not sell your information, and we do not use HealthKit data or other health or fitness information for advertising or marketing.
- Guided sessions you log (time, style, duration, and breath count) are stored on your device and, if iCloud is on for the App, sync through **your** iCloud account using Apple’s CloudKit private database. **Heart-rate readings are kept only on your iPhone. They are never stored in iCloud and are excluded from device backups.** We do not operate a server that receives any of this data, and Apple’s private-database design does not give us access to your iCloud data.
- Apple Watch heart rate is read through HealthKit so it can be shown and kept with that session. The temporary mind-and-body workout used to read heart rate is discarded and is not saved to the Health app.

**Do Not Track:** the App and this website do not track you across third-party sites or services, so they respond to browser Do Not Track signals in the same way: no tracking occurs.

This website is a static site. Our hosting provider may process technical data such as IP addresses to deliver and secure it; we do not use cookies or analytics.

## 2. Information the App stores

### Information you create in the App

When you run or manually log a breathing session, the App stores:

- when the session started and when you logged it;
- the breathing style (for example box, 4-7-8, resonant, or physiological sigh);
- how long the session lasted;
- how many guided breaths you completed, which count toward the daily ring;
- for sessions saved by earlier versions only, hold lengths from a breathing style that has since been removed. The App no longer records or shows them, and “Delete all data” removes them;
- an optional note that a session was handed over from the separate Clearer app, if you also use that app on the same iPhone.

The App also stores your preferences, such as the last style and timer settings you used. Those preferences sync with your sessions as described below.

**Calmer Breathing.** If you use the Calmer Breathing course, the App stores which steps you finished (the step, the day, and the skill) and a one-word status for each skill (new, practicing, or can do). Those two records sync through your private iCloud with your sessions if iCloud is on for the App. The rest stays on this iPhone only. It is not synced to iCloud and is not sent to us: the practice time and plan you chose, your answers to the short check questions, simple facts about the course sessions, and whether you told the App you felt light-headed so it can shorten the next step. “Delete all data” removes all of it.

**How a session felt.** If you answer the short questions about how you feel before or after a session, your answers are kept on this iPhone only, in the same on-device file as heart-rate traces. They are not synced to iCloud, are excluded from device backups, are not sent to us, and are removed by “Delete all data.”

### Health and HealthKit data

If you allow it, Clearer Breath uses Apple’s HealthKit framework. You can refuse or later change these permissions in the iOS Settings app, under Health, or by tapping Open Settings from the in-app explanation.

The App requests:

- **Heart rate (read).** During a guided session, the Apple Watch companion can read your heart rate so the iPhone can show it live and chart it with that session, including a short period after the session when a stored trace is not already kept. After a session, the iPhone may also read heart-rate samples already in Health for that window, only to draw the same chart if no stored trace is available. Heart rate is used for this display and, when captured from the Watch during the session, is saved with that session so you can see it later. It is not used to score, diagnose, or rank you.
- **Workouts (write permission).** Starting a continuous heart-rate read on Apple Watch requires a HealthKit mind-and-body workout session. The Watch companion requests permission to share workout data for that purpose. When the session ends, the workout is discarded and is **not** saved to the Health app. Clearer Breath does not write heart-rate samples, mindful minutes, or other Health records of its own.

These uses are consistent with the permission text in the App:

- iPhone read: “Clearer Breath reads your heart rate through and after each breathing session to chart it beside the session.”
- iPhone and Watch write: “During guided breathing, Clearer Breath runs a mind and body session on your Apple Watch to read your heart rate. The session isn't saved to Health.”

HealthKit access is optional. Guided breathing works without it; you will simply not see live or stored heart rate from the Watch.

### Device settings stored only on that device

The App remembers, in on-device preferences (UserDefaults), things such as whether tones, haptics, voice cues, Watch heart rate, and a plain visual are turned on, sound volume, and the background sound for each style. These settings stay on that device and are not part of the iCloud session store.

### Reminders, widget, and badges

If you set up reminders, the App stores their times, days, session style, and the words you pick or type on this iPhone only, and asks iOS to show them as local notifications. They are not sent to us or synced. Words you type start out hidden from the notification text, and you can choose to hide or show the words for any reminder. The Home Screen widget reads a small file in an on-device App Group (your last style, today’s practice time, daily ring progress, and a few start shortcuts). Badges you have earned and which Learn lessons you opened are kept in on-device preferences. None of this leaves your device. “Delete all data” clears it.

### What we do not collect

- No account, email, phone number, or password is required to use the App. If you choose “Breathe with friends,” you pick a display name (up to 20 characters) that is shared only with your group, as described below. If you email hello@noknock.co, we will have whatever you send and the address you use.
- No advertising identifiers, analytics, crash-reporting SDKs, or third-party tracking libraries.
- No microphone recording (audio is playback only: cues, voice, and soundscapes).
- No camera or photo library access in Clearer Breath.
- The App does not read your workouts or mindful minutes from Health for its own timeline. (Shared code for the separate Clearer app can do that; Clearer Breath’s screens do not.)

## 3. How this information is stored and where it goes

### On your device

Sessions and preferences are stored in a local SwiftData file on your iPhone (ClearerBreath.store in the app’s Application Support directory).

### On your iPhone only: heart rate

Heart-rate readings kept with a session, and anything the App works out from them (such as the heart-rate chart shown beside a session), are stored in a separate file on your iPhone that does not sync to iCloud and is excluded from iCloud and computer backups. If you delete the App, change phones, or restore from a backup, this heart-rate history does not come with you.


### iCloud (optional): session details

If iCloud is on for the App, session details (time, style, duration, and breath count, plus any hold lengths saved by earlier versions) and your breathing preferences sync through CloudKit in **your private iCloud database**, container `iCloud.com.noknockllc.clearer.breath`, so the same history appears on your other devices. Apple operates iCloud. We do not receive a copy of this data and cannot browse, export, or restore it.

### Apple Watch

The Watch app does not keep a session history of its own. While a guided session is running on the iPhone, the Watch may start a mind-and-body session, read heart rate, and send each reading to the iPhone over HealthKit’s workout-mirroring connection. When the session ends, the Watch discards the workout. If the iPhone and Watch are out of range or the iPhone app is no longer running, the Watch ends the session and does not keep the readings. If you tap a reminder on your Watch, the Watch passes the session style and length to your iPhone through Apple’s Watch connection so the session can start there.

### The separate Clearer app, on the same iPhone

If you also have the Clearer app from us, the two apps can pass **breathing session metadata** to each other on the device through a shared App Group (times, style, duration, and, for older sessions, hold lengths — not the stored heart-rate trace). That handover stays on the device. Each app keeps its own copy in its own store. If you do not use Clearer, this does not apply.

### Support email

If you contact us, we use your message only to reply and to handle your request, and we keep it only as long as needed for that purpose or as required by law.

### Optional: breathing with a group

If you choose “Breathe with friends,” you can start a small group of up to five people, including you. This is off until you start it. The organizer adds each person by that person’s Apple ID email or phone number in Apple’s iCloud sharing sheet. There is no open invite link. Each person in the group can see everyone else’s display name (up to 20 characters), the weekly goal, how many days that person has done a qualifying breathing session this week, whether they have done one today, and when they joined. We do not share session length, breathing style, heart rate, how a session felt, or your history.

Sharing uses Apple iCloud’s CloudKit sharing. The records live in the organizer’s private iCloud database, in a private share, and are opened only to the people the organizer adds and who accept. NoKnock LLC cannot read this data. Apple operates iCloud under Apple’s privacy policy. In addition to the display name you choose, Apple’s sharing system may show others in the group the email or phone number used to invite someone, and the name on that person’s iCloud / Apple ID account.

You can leave at any time. The organizer can also remove someone. Leaving or being removed deletes your shared record so the others no longer see your days, and does not delete your own session history or heart-rate traces. If the person who originally started the group leaves the group or deletes all data in the App, the group ends for everyone, because the shared records live in that person’s iCloud and CloudKit cannot transfer ownership. Stopping or deleting a group does not change anything in the Health app.

If you report a display name, the App opens an email to us that includes only the name shown. It does not notify the group and does not send heart rate or your session history.

You should only add people you know. Clearer Breath does not offer a public feed, a people search, an open invite link, or in-app chat.

## 4. HealthKit commitments

In line with [App Store Review Guideline 5.1.3](https://developer.apple.com/app-store/review/guidelines/#health-and-health-research) and Apple’s HealthKit documentation:

- We do not use HealthKit data, or other health or fitness information from the App, for advertising, marketing, or use-based data mining.
- We do not sell health or fitness information.
- We do not share HealthKit data with anyone. We would share it only if you expressly asked us to, and then only with a provider of a health or fitness service to you, or if the law required it. Heart-rate data is not stored in iCloud.
- The App does not write false or inaccurate data into HealthKit. The temporary Watch workout used to read heart rate is discarded and is not saved to Health.
- You can withdraw Health access at any time in iOS or watchOS Settings. That does not by itself delete sessions already stored in the App.

You should also read Apple’s own Health and Privacy information in the Health and Settings apps, which governs data in Apple’s Health store.

## 5. How we use information

We use the information described above only to:

- run guided breathing and remember your settings;
- show your session history and, when available, heart rate beside a session;
- sync session details (not heart rate) across your devices, if iCloud is on for the App;
- if you choose “Breathe with friends,” let you share only the details described above with the people in your group, through a private iCloud share;
- hand breathing session metadata to or from Clearer on the same device, if you use both apps;
- respond if you email us, including if you report a display name in a group.

We do not use this information to train general-purpose models, to advertise, or to profile you for anyone else.

## 6. Retention and deletion

Sessions remain until you delete them or delete the App’s data.

You can delete everything the App stores, on this device and in your iCloud, with Delete all data in Settings. If you started a breathing group (Breathe with friends), Delete all data also ends that group for everyone in it. If you joined a group you did not start, Delete all data removes you from that group and deletes your shared record; the group continues for everyone else.

- **One session:** on the home screen, swipe a session and delete it. If iCloud sync is on, that deletion should sync to your other devices.
- **The App on a device:** delete the App, or offload it and then delete its data, in iOS Settings.
- **iCloud copies:** turning off iCloud for the App or deleting the App on one device may not erase session details already in your iCloud account. To remove them, open Settings, tap your name, then iCloud, and manage the App’s stored data. Heart-rate history is never in iCloud; deleting the App removes it.
- **Health permissions:** Settings > Health > Data Access & Devices > Clearer Breath (or Breath Dev on test builds).
- **Ask us:** email hello@noknock.co and we will help as far as we can. Because session data lives on your devices and in your iCloud account, we cannot reach into those stores ourselves. We can delete any email you sent us.


## 7. Children’s privacy

The App is intended for adults 18 and older and is not directed at children or teens. The App does not collect personal information from anyone. If we learn that someone under 18 has emailed us, we will delete that email and any reply records we no longer need. Parents can contact hello@noknock.co.

## 8. Your privacy rights in U.S. states

Several U.S. states, including Colorado, give residents rights to access, correct, delete, or obtain a copy of personal data, and to opt out of the sale of personal data, targeted advertising, and certain profiling. Because the App keeps your data on your devices and in your own iCloud account, we generally hold no personal data about you other than emails you send us.

- We do not sell personal data, use it for targeted advertising, or profile you.
- You can view and delete sessions in the App as described above.
- To make a request about any personal data we hold (for example, your emails), email hello@noknock.co with the subject “Privacy request.” If we decline, you may appeal by replying with the subject “Privacy appeal,” and we will respond within 45 days. If you are not satisfied, you may contact your state attorney general.
- We will not discriminate against you for exercising these rights.

## 9. Changes

If we change this policy, we will update the effective date here and, when the change is material, provide an additional notice in the App or on this page. If we ever want to use information in a materially different way than this policy describes, we will ask for your consent first.

## 10. Consumer health data (Washington, Nevada, and similar laws)

This section is our consumer health data privacy policy.

- **What:** heart rate from Apple Health and Apple Watch, read only if you turn on Watch heart rate and grant Health permission. We also treat session details (style, duration, breath count) and your answers about how a session felt as health-related. The answers about how a session felt stay on your iPhone.
- **Source:** you, your Apple Watch, and Apple Health on your iPhone.
- **Purpose and processing:** to show your heart rate during a session and chart it with that session, and to show how a session felt, entirely on your device. We do not receive this data.
- **Sharing:** we do not share or sell consumer health data with any third party or affiliate. If you choose “Breathe with friends,” you direct a private iCloud share, to the people in your group, of only these details: display name, weekly goal, how many days you have done a qualifying breathing session this week, whether you have done one today, and when you joined. Heart rate and how a session felt are never shared and are never synced to iCloud. Apple stores synced session details, and any group records you choose to share, in a private iCloud account on your behalf.
- **Your rights:** you can stop collection at any time in Settings > Health > Data Access & Devices > Clearer Breath, and delete sessions in the App. To ask about or delete any data we hold (emails), contact hello@noknock.co. To appeal, reply with “Privacy appeal.”
- **Tracking:** no third party collects information about you across apps or websites through the App or this site.
- **Changes:** see “Changes” above. Effective date: December 2, 2026.

## 11. Contact

NoKnock LLC · 1500 N Grant St, Ste N, Denver, CO 80203, USA · hello@noknock.co · (720) 468-0670
