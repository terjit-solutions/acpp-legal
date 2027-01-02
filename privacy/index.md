---
title: ACPP Operations - Privacy Policy
lang: en
---

{% include langswitch.html lang="en" page="privacy" %}

# ACPP Operations: Privacy Policy

**Effective date:** December 28, 2026
**Version:** 1.2

## Who runs this app

ACPP Operations is the internal operations app of the African Conference for Peace, held in Nouakchott, Mauritania, on January 12-14, 2027. It is for conference admins, fleet managers, hotel desks, drivers and staff or volunteers. There is no public sign-up: an admin creates every account. The app is available on the App Store for iPhone and through an install link on Android.

The data controller is: Ely Boidaha, East Lansing, Michigan, USA.
Contact for privacy questions: elyboidaha@gmail.com

## What data we collect

- **Your name and username.** An admin enters them when creating your account. You can change your name in your profile. We do not collect your email address: the sign-in name is a username kept internally as `username@acpp.local`.
- **Your account ID**, which links your actions to your account.
- **Your phone number**, if an admin enters it (staff and drivers).
- **Your photo**, if you or an admin adds one to your profile. It is optional. The app opens your camera or photos only when you choose to add one. It makes the picture small on your phone and sends only that small picture, without the place or time it was taken.
- **The drawing shown until you add a photo**, if you or an admin chooses one: whether it is a man or a woman, its skin tone and its look. It is optional, it does not have to look like you, and the app never works it out from your name or photo. It is used only to show that drawing next to your name.
- **Your precise location**, only while you are a driver on duty or a staff member or volunteer clocked in, including while the app is in the background. A driver on duty is tracked continuously (about every 15 seconds or 10 metres), with the position's accuracy and the time. A clocked-in staff member or volunteer sends a check-in about every hour (about every 60 minutes; an admin can set 15 to 120 minutes), plus an alert when they leave or re-enter the work zone. Location stops when you end your shift or clock out; your phone shows that location is in use while it runs. Ride pickup and destination points that users save are also stored.
- **Names of guests and the number of passengers** that a hotel desk, fleet manager or admin enters for a ride, and the ride's pickup, destination, times and status. Admins can also keep a guest list: each guest's name, hotel and whether they are a VIP.
- **A device identifier (push token)**, so the app can send you work notifications (for example ride offers). No app user can read push tokens. The device model and operating system version are also sent with a crash report, to diagnose it.
- **Crash and performance data**, if the app crashes: the error, the app and phone software version, and anonymous crash-free-session counts. They are not linked to your name, and locations, phone numbers, names and long numbers are removed before they are sent.
- **A record of what you do in the app** (for example, a ride you ordered or an account an admin changed). The conference keeps this audit record to account for its operations. It cannot be edited.
- **Your password, as described below.**

We do not use your data for advertising. We do not track you across other apps or websites. We do not sell your data.

**Passwords.** Sign-in is handled by Supabase Authentication. During the conference event, we also keep an encrypted copy of the password that an administrator sets when creating or resetting a non-admin account. Authorised administrators can view the password of non-admin accounts to help the account holder sign in; the passwords of admin accounts cannot be viewed. Each view is recorded (who viewed whose account, never the password itself). If you set your own password, that copy is deleted and your new password cannot be viewed by anyone. All stored copies are deleted 7 days after the event ends, and new passwords are issued.

**Driver phone numbers.** Your phone number is visible to the fleet manager and operations, and to the hotel for the ride you're on or when no driver answers its request.

**Profile photos.** Admins can see every photo. A driver's photo is also visible to the fleet manager, and to the hotel for the ride the driver is on, only during that ride. Other drivers and staff cannot see your photo. You can change or remove it at any time in your profile, and an admin can too. A removed photo is deleted at once; the audit record shows only that a photo was added or removed, never the photo. The drawing is seen by the same people as the photo would be. A name you change shows at once wherever your name is shown; the audit record keeps the old name, and for the drawing only that one was chosen, by whom and when.

**Features not in this release.** The database also holds tables for finance, fuel purchases (with photos) and auditing. They are switched off in this release: no screen can reach them and no account for those roles is created. If they are switched on later, this policy will be updated first.

## Why we use it

Only to run the conference and to plan the next one:

- to offer each ride to the nearest free driver, and to share rides fairly between drivers who are about as near;
- to record staff attendance at their workplace (clock-in works only inside the work zone);
- to show fleet managers and hotel desks where a driver is and when the car will arrive, for their rides;
- to measure how long rides take, compare drivers' ride times and plan how many cars are needed, using the ride records and drivers' positions while on duty;
- to send you notifications about your work;
- to keep an audit record, and to fix crashes and keep the app running well.

## Who can see what

Inside the conference, people see only what their role needs. Colleagues never see your location. Admins see attendance and, to check it, the recorded positions. The fleet manager and admins see drivers' last known positions, phones, cars and rides, including guest names and the guest list. A hotel desk sees the driver, car, guest names and estimated arrival for its own rides, and the guest list of its own hotel. A driver sees the guest names of the ride they are driving, only during that ride. Reports that compare drivers' ride times are prepared for the conference organizers and are not shown in the app.

## How long we keep it

- **Location points:** deleted automatically 90 days after the end of the conference, that is from April 15, 2027. A position recorded after the conference is deleted 90 days after the day it was recorded.
- **Guest names, on rides and in the guest list:** deleted automatically 90 days after the end of the conference, that is from April 15, 2027. Names on a ride ordered after the conference are kept until 90 days after the day of that ride, then deleted automatically. The number of passengers and the VIP mark stay in the records, without the names.
- **Attendance records** (clock-in and clock-out times and place): kept 2 years.
- **Ride records and the audit record:** kept 10 years. Routine position updates are not kept in the audit record. Ride times and distances worked out from drivers' positions are kept with the ride records, without the positions themselves.
- **Stored passwords:** deleted 7 days after the event ends.
- **Your photo and your drawing:** until you or an admin removes the photo or changes the drawing, or you delete your account. If an admin closes your account, they stay with it until you ask for them to be deleted.
- **Your account:** until you ask for it to be deleted, or until an admin closes it after the event.

## Who we share it with

Only with the services that run the app:

- **Supabase** hosts the database, sign-in and storage.
- **Expo, Apple and Google** deliver push notifications (Apple on iPhone, Google on Android).
- **Expo (EAS Update)** delivers app updates; it receives the device's IP address and app version.
- **Apple Maps** draws maps on iPhone; **Google Maps** draws them on Android.
- **Sentry** receives crash and performance data without your name.

## Your rights: access and deletion

You can ask to see your data, to correct it or to delete your account.

- **In the app:** open the Profile tab and tap "Delete my account". The request archives your account at once, which signs you out, deletes your photo and your drawing, and notifies an admin.
- **Or write to** elyboidaha@gmail.com, or ask a conference admin.

Within 30 days, an admin removes or anonymizes your personal details: name, phone number and username. Audit and financial records are kept as long as required for financial and audit purposes; personal details elsewhere are removed on request. These kept records may still contain the name, phone number and username they were made with. Except for your photo and your drawing, which are deleted at once, deletion is done by an admin by hand. The request is refused, with a message saying what to do, if you are the last admin, a driver on duty, a staff member clocked in, or a driver, hotel desk or fleet user with an open ride or order. Demo accounts used for app review cannot use this request.

## Security

Communication with the servers uses HTTPS. Each role can only read the data its role needs; this is enforced in the database, not only in the app. The signed-in session is stored encrypted on your phone, with a key held in the iOS Keychain (iPhone) or the Android Keystore (Android).

## Children

The app is for adult conference staff and is not directed at children.

## Changes

If this policy changes, we update this page and its effective date.
