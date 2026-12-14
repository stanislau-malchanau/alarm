---
title: Politique de confidentialité de Mon Réveil
lang: fr
---

# Politique de confidentialité d’Alarm Clock: Wake Up Game

*Ceci est une traduction. En cas de divergence avec la [version anglaise](../privacy), la version anglaise prévaut.*

Date d’entrée en vigueur : 2026-12-14

Cette politique explique comment Alarm Clock: Wake Up Game (affichée « Mon Réveil » sur votre écran d’accueil, l’« App »), développée par Stanislau Malchanau (« nous »), traite vos informations. En bref : **nous ne collectons, ne vendons ni ne partageons vos données personnelles. Vos alarmes, vos matins et les photos de vos missions restent sur votre iPhone (et dans votre propre iCloud, si vous l’utilisez). Nous n’exploitons aucun serveur pour l’App. Les photos des missions ne sont jamais conservées ni envoyées nulle part ; seuls une petite empreinte et une miniature restent sur votre iPhone.**

## 1. Données conservées par l’App

L’App conserve sur votre appareil : vos alarmes (heure, jours, nom, mission et sa difficulté, réglages de la vérification du réveil, de la répétition et des alarmes de rappel), vos matins (quand une alarme a sonné, quand sa mission a été faite, combien de sonneries il a fallu, si la vérification du réveil a été réussie et le résultat du matin), vos siestes au casque (début, heure du réveil, son et façon dont elles se sont terminées), les références de mission que vous configurez (voir la section 4), les réponses choisies dans l’histoire du premier lancement (ce qui vous empêche de vous réveiller, l’heure, la mission) et vos réglages (coucher, musique, sons, vibrations).

## 2. Alarmes (AlarmKit)

Les alarmes sonnent via AlarmKit d’Apple, le service d’alarmes du système : elles sonnent donc même lorsque l’App est fermée, en mode silencieux et en mode Concentration. L’App ne transmet à iOS que ce dont une alarme a besoin : son heure, ses jours, son titre et son son. AlarmKit les conserve sur votre iPhone conformément à la Politique de confidentialité d’Apple (https://www.apple.com/legal/privacy/). Vous pouvez l’autoriser ou l’arrêter à tout moment dans Réglages d’iOS > Mon Réveil.

## 3. Mouvement

Les missions Pas, Secouer et Développé militaire lisent les capteurs de mouvement de votre iPhone (Mouvements et forme, si vous l’autorisez pour les pas) uniquement pendant qu’une mission est en cours, pour la compter. Les pas et les mouvements ne sont pas enregistrés et ne quittent jamais votre appareil. L’App ne lit pas Apple Santé.

## 4. Appareil photo : missions photo et code-barres

Si vous choisissez la mission photo, code-barres ou lumière, l’App utilise l’appareil photo pendant que vous la configurez et pendant que la mission est en cours. Lorsque vous prenez une photo de référence (par exemple de votre évier ou de votre machine à café), l’App ne garde qu’une empreinte numérique de l’image, calculée sur votre iPhone par le framework Vision d’Apple, et une petite miniature pour que vous la reconnaissiez ; la photo elle-même n’est pas conservée. Une mission code-barres garde le texte du code. Pendant une mission, les images de l’appareil photo sont comparées sur votre iPhone et effacées aussitôt. Rien de l’appareil photo n’est jamais envoyé ni à nous, ni aux statistiques, ni à iCloud, ni à qui que ce soit. L’App ne lit pas votre photothèque.

## 5. Sieste au casque

En « Sieste au casque », l’App joue un son pour dormir et le son du réveil dans votre casque ou vos écouteurs pendant qu’elle tourne en arrière-plan, et elle surveille seulement s’ils sont connectés, afin de ne jamais sonner par le haut-parleur. Au cas où le casque ne serait plus là, une alarme de rappel AlarmKit est prévue quelques minutes plus tard. L’App n’enregistre aucun son et n’utilise pas le micro.

## 6. iCloud

Si vous êtes connecté à iCloud, l’App peut synchroniser vos alarmes, vos matins, vos siestes au casque et vos réglages via CloudKit d’Apple, dans la base de données privée de votre propre compte iCloud, afin qu’ils soient sur vos autres appareils et sur un nouveau téléphone. Chaque enregistrement porte un identifiant aléatoire de l’iPhone sur lequel il a été créé (l’App le crée elle-même et le garde uniquement sur cet iPhone), afin qu’une alarme ne sonne que sur l’iPhone où elle a été activée et qu’un matin ne compte qu’une fois. Les références de mission (section 4) ne sont jamais synchronisées. Nous ne pouvons ni voir ni lire vos données iCloud. Lorsqu’un élément change, le service de notifications push d’Apple peut réveiller l’App pour qu’elle récupère la modification ; cette notification ne contient aucune de vos données.

## 7. Notifications, widgets et activités en direct

Les notifications, les widgets et les activités en direct (par exemple un compte à rebours avant la prochaine sonnerie ou la mission qui attend) sont créés sur votre iPhone à partir des données de l’App. Rien n’est envoyé à un serveur pour eux.

## 8. Achats

Les abonnements sont vendus et traités par Apple via l’App Store. Nous ne recevons pas vos informations de paiement. Apple indique à l’App si votre abonnement est actif, quelle formule vous avez choisie et son prix, si le renouvellement est activé et si une offre est disponible pour votre compte Apple ; la section 9 précise ce qui en est transmis à nos statistiques d’utilisation.

## 9. Statistiques d’utilisation et rapports de plantage

Pour savoir quelles fonctions aident et où l’App gêne, l’App envoie des signaux d’utilisation anonymes à TelemetryDeck, un service de statistiques de TelemetryDeck GmbH (Augsbourg, Allemagne) dont les serveurs sont dans l’UE. Son code est le seul code de l’App qui ne provient ni d’Apple ni de nous. Un signal désigne une action dans l’App : par exemple, qu’une étape du premier lancement a été terminée et laquelle de ses réponses à choix a été choisie (ce qui empêche de se réveiller, le type et la difficulté de la mission, si l’alarme d’essai a sonné ou a été refusée), qu’une alarme a été réglée (le type de sa mission et si la vérification du réveil est activée), qu’une mission a été faite, qu’une feuille ou une astuce a été ouverte, que l’écran d’abonnement ou une offre a été affiché, une formule choisie, ou qu’un abonnement a été souscrit, renouvelé, restauré, terminé ou remboursé, que l’App a demandé une note, ou, sous forme de court code d’erreur, que quelque chose n’a pas fonctionné, par exemple l’App Store qui ne répond pas. Il est accompagné d’un horodatage arrondi à l’heure et d’informations techniques générales : les versions de l’App et d’iOS, le modèle de l’appareil, la langue, la région et le fuseau horaire, ainsi que des réglages d’affichage et d’accessibilité comme le mode sombre ou la taille du texte. Lorsqu’un abonnement commence ou se renouvelle, son signal contient aussi la formule, son prix converti en dollars américains, la devise et le pays de votre App Store.

Un signal ne contient jamais les heures de vos alarmes, leurs noms, vos heures de réveil, rien de l’appareil photo ni des capteurs de mouvement, ni votre nom, votre adresse e-mail, votre compte Apple ou votre position. Votre installation n’est identifiée que par un identifiant aléatoire que l’App sale et hache avant l’envoi, de sorte que les signaux ne peuvent pas être reliés à vous ni suivis d’une app à l’autre. TelemetryDeck ne conserve aucune adresse IP et n’utilise aucun cookie. Nous ne regardons ces signaux que comme des statistiques pour améliorer l’App ; nous ne les vendons pas, ne les partageons pas avec des annonceurs et ne les utilisons pas pour vous suivre. L’App ne contient aucun code publicitaire ou de pistage et ne vous suit pas dans d’autres apps ou sites web.

Par ailleurs, si vous choisissez de partager des analyses avec les développeurs d’apps dans Réglages iOS > Confidentialité et sécurité > Analyses et améliorations, Apple peut nous fournir des statistiques d’utilisation et des rapports de plantage agrégés et anonymes. Ils ne vous identifient pas.

## 10. Game Center

Si vous êtes connecté à Game Center, les succès pour les matins levés, les bonnes semaines et les siestes au casque sont communiqués à Game Center d’Apple sous votre compte Game Center et traités conformément à la Politique de confidentialité d’Apple. Un succès indique seulement qu’une étape a été atteinte ; aucune heure de réveil n’est envoyée, et il n’y a pas de classements. Nous ne recevons pas votre identité Game Center.

## 11. Ce que l’App ne fait pas

L’App ne suit pas et ne diagnostique pas votre sommeil, et elle ne lit ni votre position, ni vos contacts, ni votre photothèque, ni votre micro, ni Apple Santé. Elle n’a ni compte, ni connexion, ni publicité, ni messagerie, ni fil public.

## 12. Enfants

L’App ne s’adresse pas aux enfants de moins de 13 ans et ne collecte sciemment aucune information personnelle auprès de quiconque, y compris des enfants de moins de 13 ans (ou de l’âge équivalent dans votre pays). Tout ce qu’une personne saisit reste sur son appareil et dans son propre iCloud.

## 13. Conservation et suppression des données

Les données restent aussi longtemps que vous les gardez. Vous pouvez supprimer une alarme ou une référence de mission dans l’App à tout moment. Vous pouvez supprimer tout ce que l’App conserve en supprimant l’App, et ses données dans iCloud dans Réglages d’iOS > [votre nom] > iCloud > Gérer le stockage du compte > Mon Réveil. Comme nous n’en avons aucune copie, il n’y a rien d’autre à supprimer de notre côté. Les signaux d’utilisation sont anonymes et ne peuvent pas vous être associés : il n’existe donc aucun dossier personnel à consulter ou à supprimer.

## 14. Vos droits

Selon l’endroit où vous vivez (par exemple en vertu du RGPD dans l’UE, du UK GDPR, du CCPA/CPRA en Californie, de l’APPI au Japon, de la PIPA en Corée ou de la LGPD au Brésil), vous pouvez avoir le droit d’accéder à vos données personnelles, de les rectifier, de les supprimer et de les transférer, ainsi que de vous opposer à leur traitement ou de le limiter. Comme nous ne détenons pas vos données, vous pouvez exercer ces droits directement sur votre appareil et dans iCloud, comme décrit ci-dessus. Vous pouvez aussi nous contacter pour toute demande ou question, et vous pouvez déposer une plainte auprès de votre autorité locale de protection des données.

Nous ne vendons ni ne partageons d’informations personnelles au sens du CCPA/CPRA.

## 15. Modifications

Si cette politique change, nous mettrons à jour la date d’entrée en vigueur ci-dessus et, pour les changements importants, nous vous en informerons dans l’App.

## 16. Contact

Stanislau Malchanau, Biélorussie
E-mail : 7tam.official@gmail.com
