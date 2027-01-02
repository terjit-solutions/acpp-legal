---
title: ACPP Operations - Politique de confidentialité
lang: fr
---

{% include langswitch.html lang="fr" page="privacy" %}

# ACPP Operations : Politique de confidentialité

**Date d'effet :** 28 décembre 2026
**Version :** 1.2

## Qui gère cette application

ACPP Operations est l'application interne de l'équipe des opérations de la Conférence africaine pour la paix, à Nouakchott (Mauritanie), du 12 au 14 janvier 2027. Elle est réservée aux administrateurs, responsables de flotte, réceptions d'hôtel, chauffeurs et personnel ou bénévoles. Il n'y a pas d'inscription publique : un administrateur crée chaque compte. L'application est disponible sur l'App Store pour iPhone et par un lien d'installation sur Android.

Responsable du traitement : Ely Boidaha, East Lansing, Michigan, États-Unis.
Contact pour les questions de confidentialité : elyboidaha@gmail.com

## Données collectées

- **Votre nom et votre identifiant**, saisis par un administrateur. Vous pouvez changer votre nom dans votre profil. Nous ne collectons pas votre adresse e-mail.
- **L'identifiant de votre compte**, qui relie vos actions à votre compte.
- **Votre numéro de téléphone**, si un administrateur le saisit (personnel et chauffeurs).
- **Votre photo**, si vous ou un administrateur en ajoutez une à votre profil. Elle est facultative. L'application n'ouvre l'appareil photo ou vos photos que lorsque vous choisissez d'en ajouter une. Elle réduit l'image sur votre téléphone et n'envoie que cette petite image, sans le lieu ni l'heure de la prise de vue.
- **Le dessin affiché tant que vous n'avez pas de photo**, si vous ou un administrateur en choisissez un : un homme ou une femme, le teint et l'apparence du dessin. Il est facultatif, il n'a pas à vous ressembler, et l'application ne le déduit jamais de votre nom ni de votre photo. Il sert uniquement à afficher ce dessin à côté de votre nom.
- **Votre position précise**, uniquement pendant votre service (chauffeur) ou votre pointage (personnel et bénévoles), y compris lorsque l'application est en arrière-plan. Un chauffeur en service est suivi en continu (environ toutes les 15 secondes ou tous les 10 mètres) ; une personne pointée envoie un point de présence environ toutes les heures (environ toutes les 60 minutes, réglable par un administrateur de 15 à 120 minutes), plus une alerte à la sortie ou au retour dans la zone de travail. Elle s'arrête à la fin du service ou au départ ; votre téléphone indique que la position est utilisée. Les points de départ et de destination enregistrés par les utilisateurs sont aussi conservés.
- **Les noms des invités et le nombre de passagers** saisis par une réception d'hôtel, un responsable de flotte ou un administrateur pour une course, avec le départ, la destination, les heures et l'état de la course. Les administrateurs peuvent aussi tenir une liste d'invités : le nom de chaque invité, son hôtel et s'il est VIP.
- **Un identifiant d'appareil (jeton de notification)**. Aucun utilisateur ne peut le lire. Le modèle de l'appareil et la version du système sont aussi envoyés avec un rapport de plantage, pour le diagnostiquer.
- **Les données de plantage et de performance** (l'erreur, les versions du logiciel, des comptages anonymes de sessions sans plantage), sans votre nom ; positions, téléphones, noms et longs numéros sont retirés avant l'envoi.
- **Un historique de vos actions** dans l'application, conservé pour rendre compte des opérations ; il ne peut pas être modifié.
- **Votre mot de passe, comme indiqué ci-dessous.**

Nous n'utilisons pas vos données pour la publicité ni pour vous suivre dans d'autres applications. Nous ne vendons pas vos données.

**Mots de passe.** La connexion est gérée par Supabase Authentication. Pendant l'événement, nous conservons aussi une copie chiffrée du mot de passe qu'un administrateur définit à la création ou à la réinitialisation d'un compte non administrateur. Les administrateurs autorisés peuvent consulter le mot de passe des comptes non administrateurs pour aider le titulaire du compte à se connecter ; les mots de passe des comptes administrateurs ne peuvent pas être consultés. Chaque consultation est enregistrée (qui a consulté quel compte, jamais le mot de passe). Si vous choisissez votre propre mot de passe, cette copie est supprimée et personne ne peut consulter votre nouveau mot de passe. Toutes les copies conservées sont supprimées 7 jours après la fin de l'événement, et de nouveaux mots de passe sont délivrés.

**Numéros de téléphone des chauffeurs.** Votre numéro de téléphone est visible par le responsable de flotte et les opérations, et par l'hôtel pour la course sur laquelle vous êtes ou lorsqu'aucun chauffeur ne répond à sa demande.

**Photos de profil.** Les administrateurs voient toutes les photos. Celle d'un chauffeur est aussi visible par le responsable de flotte, et par l'hôtel pour la course en cours, seulement pendant cette course. Les autres chauffeurs et le personnel ne voient pas votre photo. Vous pouvez la changer ou la supprimer à tout moment dans votre profil, et un administrateur aussi. Une photo supprimée est effacée aussitôt ; l'historique d'audit indique seulement qu'une photo a été ajoutée ou supprimée, jamais la photo. Le dessin est visible par les mêmes personnes que la photo. Un nom que vous changez apparaît aussitôt partout où votre nom est affiché ; l'historique d'audit garde l'ancien nom et, pour le dessin, seulement qu'un dessin a été choisi, par qui et quand.

**Fonctions absentes de cette version.** La base de données contient aussi des tables pour la finance, les achats de carburant (avec photos) et l'audit. Elles sont désactivées : aucun écran n'y mène et aucun compte de ces rôles n'est créé. Si elles sont activées plus tard, cette politique sera mise à jour d'abord.

## Finalités

Uniquement le fonctionnement de la conférence et la préparation de la prochaine : proposer chaque course au chauffeur libre le plus proche, en répartissant équitablement les courses entre chauffeurs à distance semblable, enregistrer la présence du personnel (le pointage ne fonctionne que dans la zone de travail), montrer aux responsables de flotte et aux hôtels où est le chauffeur et quand la voiture arrive pour leurs courses, mesurer la durée des courses, comparer les temps de course des chauffeurs et prévoir le nombre de voitures nécessaires (à partir des courses enregistrées et des positions des chauffeurs en service), envoyer des notifications de travail, tenir l'historique d'audit, corriger les plantages et suivre le bon fonctionnement.

## Qui voit quoi

Chacun ne voit que ce que son rôle exige. Vos collègues ne voient jamais votre position. Les administrateurs voient les pointages et, pour les vérifier, les positions enregistrées. Le responsable de flotte et les administrateurs voient les dernières positions des chauffeurs, leurs téléphones, voitures et courses, y compris les noms des invités et la liste d'invités. Une réception d'hôtel voit le chauffeur, la voiture, les noms des invités et l'heure d'arrivée estimée de ses propres courses, ainsi que la liste d'invités de son propre hôtel. Un chauffeur voit les noms des invités de la course qu'il conduit, seulement pendant cette course. Les rapports qui comparent les temps de course des chauffeurs sont préparés pour les organisateurs de la conférence et n'apparaissent pas dans l'application.

## Durée de conservation

- **Positions :** supprimées automatiquement 90 jours après la fin de la conférence, soit à partir du 15 avril 2027. Une position enregistrée après la conférence est supprimée 90 jours après le jour de son enregistrement.
- **Noms d'invités, sur les courses et dans la liste d'invités :** supprimés automatiquement 90 jours après la fin de la conférence, soit à partir du 15 avril 2027. Les noms liés à une course commandée après la conférence sont conservés jusqu'à 90 jours après le jour de cette course, puis supprimés automatiquement. Le nombre de passagers et la mention VIP restent dans les registres, sans les noms.
- **Pointages** (heures d'arrivée et de départ, lieu) : conservés 2 ans.
- **Courses et historique d'audit :** conservés 10 ans. Les mises à jour de position courantes ne sont pas conservées dans l'historique. Les durées et distances de course calculées à partir des positions des chauffeurs sont conservées avec les courses, sans les positions elles-mêmes.
- **Mots de passe conservés :** supprimés 7 jours après la fin de l'événement.
- **Votre photo et votre dessin :** jusqu'à ce que vous ou un administrateur supprimiez la photo ou changiez le dessin, ou que vous supprimiez votre compte. Si un administrateur clôture votre compte, ils y restent jusqu'à ce que vous demandiez leur suppression.
- **Votre compte :** jusqu'à votre demande de suppression, ou jusqu'à sa clôture par un administrateur après l'événement.

## Partage

Uniquement avec les services qui font fonctionner l'application : Supabase (base de données, connexion, stockage), Expo, Apple et Google (notifications : Apple sur iPhone, Google sur Android), Apple Plans (cartes sur iPhone), Google Maps (cartes sur Android) et Expo (EAS Update), qui fournit les mises à jour de l'application et reçoit l'adresse IP de l'appareil et la version de l'application, et Sentry (données de plantage et de performance sans votre nom).

## Vos droits : accès et suppression

Vous pouvez demander à voir vos données, à les corriger ou à supprimer votre compte : dans l'application, ouvrez l'onglet Profil et touchez « Supprimer mon compte » (le compte est archivé aussitôt, ce qui vous déconnecte, votre photo et votre dessin sont effacés et un administrateur est prévenu) ; ou écrivez à elyboidaha@gmail.com, ou demandez à un administrateur. Sous 30 jours, un administrateur supprime ou anonymise votre nom, votre numéro de téléphone et votre nom d'utilisateur. Les registres d'audit et financiers sont conservés aussi longtemps que l'exigent les obligations financières et d'audit ; les données personnelles ailleurs sont supprimées sur demande. Ces registres conservés peuvent encore contenir le nom, le numéro de téléphone et le nom d'utilisateur avec lesquels ils ont été créés. Sauf pour la photo et le dessin, effacés aussitôt, la suppression est faite à la main par un administrateur. La demande est refusée, avec un message qui explique quoi faire, si vous êtes le dernier administrateur, un chauffeur en service, une personne pointée, ou un chauffeur, une réception d'hôtel ou un responsable de flotte avec une course ou commande ouverte. Les comptes de démonstration utilisés pour l'examen de l'application ne peuvent pas utiliser cette demande.

## Sécurité

Les échanges avec les serveurs utilisent HTTPS. Chaque rôle ne lit que les données dont il a besoin, ce qui est imposé dans la base de données et pas seulement dans l'application. La session est chiffrée sur votre téléphone, avec une clé conservée dans le Trousseau iOS (iPhone) ou le Keystore Android (Android).

## Enfants

L'application est destinée au personnel adulte de la conférence.

## Modifications

En cas de changement, nous mettons à jour cette page et sa date d'effet.
