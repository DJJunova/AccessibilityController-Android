# Accessibility Controller — Android

Contrôlez votre téléphone **sans les mains** : gestes du visage, regard, voix et sons déplacent un
curseur et déclenchent des actions (toucher, retour, accueil, défilement, saisie de texte). Conçu
pour les personnes à mobilité réduite.

> *Control your phone hands-free: face gestures, gaze, voice and sounds move a cursor and trigger
> actions. Built for people with limited mobility.*

## Télécharger

➡️ **[Dernière version (APK)](../../releases/latest)** — onglet **Releases**.

Après le téléchargement (hors Play Store), Android affichera un avertissement « sources inconnues » :
c'est normal, autorisez l'installation. À la première ouverture, un assistant vous guide pour les
autorisations (caméra, affichage par-dessus les apps, service d'accessibilité). **Android 14.0+**.

## Fonctionnalités

- Contrôle facial (25 gestes), contrôle oculaire (calibration 16 points, ou mesure directe des yeux
  en 32 points, expérimentale), auto-clic (dwell)
- Souris à balayage : tout le téléphone avec un seul bouton, geste, mot ou bruit
- Clavier virtuel dans les 13 langues : touches classiques ou grandes touches, accents en un appui, mots
  proposés, flèches et copier-coller, plus de 1 900 emojis, thèmes, lecture à voix haute et balayage à un
  seul bouton
- Commandes vocales et actions par bruit. Dictée dans les champs de texte, avec ponctuation parlée et commandes d’édition dans les 13 langues de l’application
- Interrupteurs externes : contacteur adapté, touche de clavier, bouton de manette ou touche de volume
- Commandes virtuelles : boutons et joysticks posés par-dessus les autres applications
- Domotique : lampes, volets, prises, chauffage, téléviseurs et scènes, avec 33 types de connexions
- Remplacements de texte : quelques lettres proposent un texte entier, avec votre clavier habituel
- Appel à l'aide : SMS puis appel aux proches choisis, avec la position si vous l'autorisez, après un
  compte à rebours annulable
- Synthèse vocale (« Parler ») avec pictogrammes, profils, automatisation par application
- Bouton flottant avec un menu entièrement réglable, 43 thèmes et interface en 13 langues
- Téléphones, tablettes et téléphones pliants, en portrait et en paysage

## Confidentialité

Les images de la caméra sont analysées **sur l'appareil** et ne le quittent jamais ; aucune image,
aucun son n'est enregistré. Le contrôle facial garde sur le téléphone des mesures de votre visage au
repos, jamais une image ; elles ne sont ni envoyées, ni ajoutées aux sauvegardes.

La reconnaissance vocale et la dictée se font sur l'appareil quand le téléphone le permet, sinon
elles passent par le service vocal du système, qui peut utiliser Internet.

L'Appel à l'aide envoie par SMS, uniquement quand vous le déclenchez et aux seuls contacts que vous
avez choisis, les informations que vous avez saisies (nom, message, adresse, infos médicales) et la
position si vous l'autorisez.

Le clavier virtuel retient des mots que vous écrivez avec lui, et ceux qui se suivent, pour mieux les
proposer. Il ne retient rien dans un champ de mot de passe, ni dans un champ qui demande de ne rien
apprendre (onglet privé, par exemple). « Apprendre mes mots » se désactive et « Oublier mes mots » efface
tout, dans Clavier virtuel › Prédiction. Le développeur ne les reçoit jamais.

Les remplacements de texte comparent ce que vous écrivez à vos raccourcis sur l'appareil, sans le garder
ni l'envoyer ; les champs de mot de passe ne sont jamais lus.

La Domotique parle directement à vos appareils par le Wi-Fi de la maison. Les comptes que vous choisissez
de relier (Netatmo, Govee, SmartThings, Tuya) passent par Internet, chez leur fabricant. Les clés et mots de
passe restent chiffrés sur le téléphone ; ils ne sont ajoutés en clair qu'à la sauvegarde que vous
enregistrez vous-même.

Le chat « Assistance » de la page Aide envoie au développeur, par Discord et uniquement quand vous
écrivez : votre prénom, votre message, l'e-mail et les fichiers que vous ajoutez, le modèle du
téléphone et les versions d'Android et de l'application. Rien d'autre ne lui est envoyé : pas de
compte, pas de publicité, pas de pisteur.

La sauvegarde que vous enregistrez depuis l'application contient vos réglages, dont les mots appris par le
clavier et les informations de l'Appel à l'aide. Si la sauvegarde d'Android est activée sur votre
téléphone, Android garde aussi ces réglages dans votre compte Google ; la Domotique n'y est jamais copiée.

L'application vérifie ses mises à jour auprès de GitHub.

---

© Julien Sauvageot. Le code source de l'application n'est pas publié dans ce dépôt — seules les
versions compilées (APK) sont distribuées via les **Releases**.
