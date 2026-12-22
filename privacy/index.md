---
title: ACPP Operations - Privacy Policy
---

# ACPP Operations: Privacy Policy

**Effective date:** December 21, 2026
**Version:** 1.0

## Who runs this app

ACPP Operations is the internal operations app of the African Conference for Peace, held in Nouakchott, Mauritania, on January 9-11, 2027. It is for conference admins, fleet managers, hotel desks, drivers and staff or volunteers. There is no public sign-up: an admin creates every account. The app is distributed to testers through Apple TestFlight.

The data controller is Ely Boidaha, East Lansing, Michigan, USA.
Contact for privacy questions: elyboidaha@gmail.com

## What data we collect

- **Your name and username.** An admin enters them when creating your account. We do not collect your email address: the sign-in name is a username kept internally as `username@acpp.local`.
- **Your account ID**, which links your actions to your account.
- **Your phone number**, if an admin enters it (staff and drivers).
- **Your precise location**, only while you are a driver on duty or a staff member clocked in. The app sends your position, its accuracy and the time, including while the app is in the background. It stops when you end your shift or clock out; your phone shows that location is in use while it runs. Ride pickup and destination points that users save are also stored.
- **Names of guests and the number of passengers** that a hotel desk or fleet manager enters for a ride, and the ride's pickup, destination, times and status.
- **A device push token**, so the app can send you work notifications (for example ride offers). No app user can read push tokens.
- **Crash reports**, if the app crashes. They are not linked to your name, and locations, phone numbers, names and long numbers are removed before they are sent.
- **A record of what you do in the app** (for example, a ride you ordered or an account an admin changed). The conference keeps this audit record to account for its operations. It cannot be edited.
- **Your password, as described below.**

We do not use your data for advertising. We do not track you across other apps or websites. We do not sell your data.

**Passwords.** Sign-in is handled by Supabase Authentication. During the conference event, we also keep an encrypted copy of each password that an administrator sets when creating or resetting an account. Authorised administrators can view that password to help you sign in, and each view is recorded (who viewed whose account, never the password itself). If you set your own password, that copy is deleted and your new password cannot be viewed by anyone. After the event, all stored copies are deleted and new passwords are issued.

**Driver phone numbers.** Your phone number is visible to the fleet manager and operations, and to the hotel for the ride you're on or when no driver answers its request.

**Features not in this release.** The database also holds tables for finance, fuel purchases (with photos) and auditing. They are switched off in this release: no screen can reach them and no account for those roles is created. If they are switched on later, this policy will be updated first.

## Why we use it

Only to run the conference:

- to offer each ride to the nearest free driver;
- to record staff attendance at their workplace (clock-in works only inside the venue zone);
- to show fleet managers and hotel desks where a driver is and when the car will arrive, for their rides;
- to send you notifications about your work;
- to keep an audit record, and to fix crashes.

## Who can see what

Inside the conference, people see only what their role needs. Colleagues never see your location. Admins see attendance and, to check it, the recorded positions. The fleet manager sees drivers' last known positions, phones, cars and rides, including guest names. A hotel desk sees the driver, car and estimated arrival for its own rides.

## How long we keep it

- **Location points:** deleted automatically 90 days after the end of the conference, that is from April 11, 2027. The period is a setting of the conference's administrators.
- **Attendance records** (clock-in and clock-out times and place): kept for 2 years.
- **Guest names:** deleted automatically 90 days after the end of the conference.
- **Ride records and the audit record:** kept for 10 years. Routine position updates are not kept in the audit record.
- **Stored passwords:** deleted after the event.
- **Your account:** until you ask for it to be deleted, or until an administrator closes it after the event.

## Who we share it with

Only with the services that run the app:

- **Supabase** hosts the database, sign-in and storage.
- **Expo and Apple** deliver push notifications.
- **Apple Maps** draws maps on iPhone.
- **Sentry** receives crash reports without your name.

## Your rights: access and deletion

You can ask to see your data, to correct it or to delete your account.

- **In the app:** open your Profile and tap "Delete my account". The request archives your account at once, which signs you out, and notifies an admin.
- **Or write to** elyboidaha@gmail.com, or ask a conference admin.

Within 30 days, an admin removes or anonymizes your personal details: name, phone number and username. Audit and financial records are kept as long as required for financial and audit purposes; personal details elsewhere are removed on request. These kept records may still contain the name, phone number and username they were made with. Deletion is done by an admin by hand; nothing is deleted automatically. Demo accounts used for app review cannot use this request.

## Security

Communication with the servers uses HTTPS. Each role can only read the data its role needs; this is enforced in the database, not only in the app. The signed-in session is stored encrypted on your phone, with a key held in the iOS Keychain.

## Children

The app is for adult conference staff and is not directed at children.

## Changes

If this policy changes, we update this page and its effective date.

---

# ACPP Operations : Politique de confidentialité

**Date d'effet :** 21 décembre 2026
**Version :** 1.0

## Qui gère cette application

ACPP Operations est l'application interne de l'équipe des opérations de la Conférence africaine pour la paix, à Nouakchott (Mauritanie), du 9 au 11 janvier 2027. Elle est réservée aux administrateurs, responsables de flotte, réceptions d'hôtel, chauffeurs et personnel ou bénévoles. Il n'y a pas d'inscription publique : un administrateur crée chaque compte. L'application est distribuée aux testeurs par Apple TestFlight.

Responsable du traitement : Ely Boidaha, East Lansing, Michigan, États-Unis.
Contact : elyboidaha@gmail.com

## Données collectées

- **Votre nom et votre identifiant**, saisis par un administrateur. Nous ne collectons pas votre adresse e-mail.
- **L'identifiant de votre compte**, qui relie vos actions à votre compte.
- **Votre numéro de téléphone**, si un administrateur le saisit (personnel et chauffeurs).
- **Votre position précise**, uniquement pendant votre service (chauffeur) ou votre pointage (personnel), y compris lorsque l'application est en arrière-plan. Elle s'arrête à la fin du service ou au départ ; votre téléphone indique que la position est utilisée. Les points de départ et de destination enregistrés par les utilisateurs sont aussi conservés.
- **Les noms des invités et le nombre de passagers** saisis par une réception d'hôtel ou un responsable de flotte pour une course, avec le départ, la destination, les heures et l'état de la course.
- **Un jeton de notification** de votre appareil. Aucun utilisateur ne peut le lire.
- **Les rapports de plantage**, sans votre nom ; positions, téléphones, noms et longs numéros sont retirés avant l'envoi.
- **Un historique de vos actions** dans l'application, conservé pour rendre compte des opérations ; il ne peut pas être modifié.
- **Votre mot de passe, comme indiqué ci-dessous.**

Nous n'utilisons pas vos données pour la publicité ni pour vous suivre dans d'autres applications. Nous ne vendons pas vos données.

**Mots de passe.** La connexion est gérée par Supabase Authentication. Pendant l'événement, nous conservons aussi une copie chiffrée de chaque mot de passe qu'un administrateur définit à la création ou à la réinitialisation d'un compte. Les administrateurs autorisés peuvent consulter ce mot de passe pour vous aider à vous connecter, et chaque consultation est enregistrée (qui a consulté quel compte, jamais le mot de passe). Si vous choisissez votre propre mot de passe, cette copie est supprimée et personne ne peut consulter votre nouveau mot de passe. Après l'événement, toutes les copies conservées sont supprimées et de nouveaux mots de passe sont délivrés.

**Numéros de téléphone des chauffeurs.** Votre numéro de téléphone est visible par le responsable de flotte et les opérations, et par l'hôtel pour la course sur laquelle vous êtes ou lorsqu'aucun chauffeur ne répond à sa demande.

**Fonctions absentes de cette version.** La base de données contient aussi des tables pour la finance, les achats de carburant (avec photos) et l'audit. Elles sont désactivées : aucun écran n'y mène et aucun compte de ces rôles n'est créé. Si elles sont activées plus tard, cette politique sera mise à jour d'abord.

## Finalités

Uniquement le fonctionnement de la conférence : proposer chaque course au chauffeur libre le plus proche, enregistrer la présence du personnel (le pointage ne fonctionne que dans la zone du lieu), montrer aux responsables de flotte et aux hôtels où est le chauffeur et quand la voiture arrive pour leurs courses, envoyer des notifications de travail, tenir l'historique d'audit et corriger les plantages.

## Qui voit quoi

Chacun ne voit que ce que son rôle exige. Vos collègues ne voient jamais votre position. Les administrateurs voient les pointages et, pour les vérifier, les positions enregistrées. Le responsable de flotte voit les dernières positions des chauffeurs, leurs téléphones, voitures et courses, y compris les noms des invités. Une réception d'hôtel voit le chauffeur, la voiture et l'heure d'arrivée estimée de ses propres courses.

## Durée de conservation

- **Positions :** supprimées automatiquement 90 jours après la fin de la conférence, soit à partir du 11 avril 2027.
- **Pointages :** conservés 2 ans.
- **Noms d'invités :** supprimés automatiquement 90 jours après la fin de la conférence.
- **Courses et historique d'audit :** conservés 10 ans. Les mises à jour de position courantes ne sont pas conservées dans l'historique.
- **Mots de passe conservés :** supprimés après l'événement.
- **Votre compte :** jusqu'à votre demande de suppression, ou jusqu'à ce qu'un administrateur la ferme après l'événement.

## Partage

Uniquement avec les services qui font fonctionner l'application : Supabase (base de données, connexion, stockage), Expo et Apple (notifications), Apple Plans (cartes sur iPhone) et Sentry (rapports de plantage sans votre nom).

## Vos droits : accès et suppression

Vous pouvez demander à voir vos données, à les corriger ou à supprimer votre compte : dans l'application, ouvrez votre Profil et touchez « Supprimer mon compte » (le compte est archivé aussitôt, ce qui vous déconnecte, et un administrateur est prévenu) ; ou écrivez à elyboidaha@gmail.com, ou demandez à un administrateur. Sous 30 jours, un administrateur supprime ou anonymise votre nom, votre numéro de téléphone et votre nom d'utilisateur. Les registres d'audit et financiers sont conservés aussi longtemps que l'exigent les obligations financières et d'audit ; les données personnelles ailleurs sont supprimées sur demande. Ces registres conservés peuvent encore contenir le nom, le numéro de téléphone et le nom d'utilisateur avec lesquels ils ont été créés. La suppression se fait à la main, jamais automatiquement. Les comptes de démonstration utilisés pour l'examen de l'application ne peuvent pas utiliser cette demande.

## Sécurité

Les échanges avec les serveurs utilisent HTTPS. Chaque rôle ne lit que les données dont il a besoin, ce qui est imposé dans la base de données et pas seulement dans l'application. La session est chiffrée sur votre téléphone, avec une clé conservée dans le Trousseau iOS.

## Enfants

L'application est destinée au personnel adulte de la conférence.

## Modifications

En cas de changement, nous mettons à jour cette page et sa date d'effet.

