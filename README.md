# RIP Advisor

![RIP Advisor: places to see before you die](images/banner.jpg)

**The first connected social network for single player (working with VISE)**

You play alone. You are no longer the only one there.

RIP Advisor puts a real online community inside your character's phone. Find a weird spot, take a photo, leave a terrible review: it goes live right away, and other players can open it on their own phone, set their GPS, go there and rate it in skulls.

**Tired of interactive map websites?** You don't need them anymore. It's all in your phone now.

No multiplayer, no lobby, nobody blowing up your car. Your story stays yours. Only the discoveries are shared.

### [⬇️ Download the latest version](../../releases/latest)

## 🎬 Trailer

https://github.com/user-attachments/assets/8f643494-58b6-4224-b2f4-1c0e2ecfb050

## 📱 How it works

| Find it, share it | Someone takes the bait |
|---|---|
| ![Sharing a place from the phone](images/share.jpg) | ![Opening another player's place](images/visit.jpg) |

| Get a heads-up nearby | Give your verdict |
|---|---|
| ![Notification near a place](images/notification.jpg) | ![Rating a place in skulls](images/verdict.jpg) |

## 🆕 New in 0.9.9

- **Treasure hunt:** "Hot or cold?" now tells you if you are getting warmer or colder, and your phone tells you when a new photo arrives.
- **Keyboard & mouse support** and better Xbox 360 controller support.

## Already there since 0.9.8

![The weekly treasure hunt: look at the mystery photo, search for the place, win 50 XP](images/new-mystery.jpg)

![The race of the week: a golden crown and $5,000 for the winner](images/new-crown.jpg)

![Ten new selfie poses and ten filters](images/new-selfies.jpg)

- **The weekly treasure hunt.** One mystery photo a week, the same for everyone, with no name and no location. Find the place, go there and win 50 XP. The first three to find it are shown to everyone, and the answer appears on the map the week after.
- **Hot or cold?** Stuck? Ask your phone if you are getting closer.
- **Crown of the week.** Everyone starts from zero on Monday. The best tourist of the week wears a golden crown for 7 days, seen by every player, and wins $5,000 in cash in the game.
- **10 new selfie poses**, 16 in total.
- **10 filters** for your profile picture: noir, neon, VHS tape, night vision, X-ray and more.
- **Changed:** sharing a place now gives 10 XP, the same as finding one. The XP you already have is kept.
- **Fixed:** on some screens, photos did not match the frame of the viewfinder.

## Already there since 0.9.7

https://github.com/user-attachments/assets/edacb665-b55a-443e-93bd-2fbe73881368

| A map in your phone | Know who survived |
|---|---|
| ![Every shared place on a map, inside the phone](images/new-map.jpg) | ![The activity feed: who found and rated your places](images/new-activity.jpg) |

| Put a face on it | Sharper photos |
|---|---|
| ![The six selfie poses](images/new-selfie.jpg) | ![The same photo before and after the update](images/new-photos.jpg) |

**See any photo bigger**

![A photo opened from a review, zoomed in, then full screen](images/new-zoom.jpg)

- **The map is in your phone.** Every shared place on a full map: zoom, filter by category, pick a pin, set the GPS.
- **Activity.** See who found or rated your places, and what just happened everywhere.
- **Profile pictures.** Take a selfie, or shoot anything else. It shows next to your nickname.
- **Sharper photos**, four times more detailed.
- **See it bigger.** Open any photo from its review, zoom in up to full screen and move around.

## Features

- **A living, shared map**, right in the app. Every place comes from a real player, and new ones appear as people post them.
- **A real phone app.** It opens on the actual phone screen, from its own icon.
- **Share your discoveries.** Take a photo with the phone, write a title and a review, pick one of 10 categories. Out of ideas? Use a ready-made message.
- **Go and see.** Set the GPS to any place, go there and it counts as found.
- **Rate it in skulls**, from 0 to 5. You can only rate places you have actually been to.
- **Activity feed and profile pictures.** Know who survived your places, and put a face on the culprits.
- **Weekly treasure hunt.** One mystery photo, no clue, 50 XP for everyone who finds the place.
- **World leaderboard.** Pick a nickname, earn XP for every place you find or share, and climb the ranking of the best explorers.
- **Discreet notifications** when you pass near a place you have not found yet. You can turn off the sound, or the notifications altogether, in the settings.
- **No spoilers, both ways.** Mark your own post as a spoiler to hide its review and photo from others until they find the place. Or turn on "Hide the spoilers" in the settings: every place you have not found yet stays secret, and the GPS only points to the area.
- **4 languages**: English, French, Spanish and Italian, with a Translate button for reviews written in another language.
- **Keyboard, mouse, Xbox and PlayStation controllers** (Xbox 360 to Series, PS4 / PS5), metres or feet, following your game settings.

![Places shared by other players](images/discover.jpg)

![A place and its reviews](images/review.jpg)

## Requirements

- **VISE 0.9.0 or newer**, downloaded from its official page only
- An Internet connection

Played in-game on VISE 0.9.0, and it passes our automated tests on 0.9.0 and 0.9.5. Feedback on newer versions is welcome.

## Installation

1. Close the game.
2. Download **RIP-Advisor-0.9.9.zip** from the [latest release](../../releases/latest).
3. Copy its `plugins` and `scripts` folders into the folder where VISE is installed, next to your runner's `.exe`. Accept to merge the folders.
4. Start the game, load your save, take out your phone and open **RIP Advisor**. If the icon is missing, take out your phone and press **F8**.
5. Choose a nickname. That's it.

**Updating?** Follow the same steps and replace the files when asked. Your account is kept.

## Good to know

- **What is public:** your nickname, your profile picture, your reviews, their location in the game and the photos you attach. Other players also see which places you find and how you rate them. Do not use your real name.
- **What is sent:** photos only show the game. There is no e-mail and no password. Your IP address is only used, in scrambled form, to limit how many accounts are created per day.
- **Content is written by players** and is not checked before it appears. If something is out of line, use the Report button so it can be moderated.
- **Your account lives on your PC**, in `%LOCALAPPDATA%\RIPAdvisor`. If you delete that folder, the account cannot be recovered. You can delete your account and everything you posted from the app's settings.

## Troubleshooting

Something wrong? Tell me your VISE version, your graphics card, your controller if it is involved and what happened, and attach your `vise.log` file (it is next to your runner's `.exe`). Before posting it publicly, check that it does not show your Windows user name.

## Uninstall

Close the game and delete `plugins/rip-advisor.asi`, `plugins/rip-advisor.ini`, `scripts/rip_advisor.luau`, the `scripts/rip_advisor` folder and the `scripts/lib/rip_advisor_*.luau` files.

<details>
<summary><b>🇫🇷 En français</b></summary>

**Le premier réseau social connecté du jeu solo.** Trouve un endroit bizarre, prends une photo, laisse un avis épouvantable : il est en ligne tout de suite, et les autres joueurs peuvent mettre le GPS, aller voir sur place et le noter en têtes de mort.

**Marre des sites de cartes interactives ?** Plus besoin, tout est dans ton téléphone. Et chaque découverte te fait grimper dans le classement mondial des explorateurs.

**Nouveau dans la 0.9.9 :**
- **Chasse au trésor :** « Chaud ou froid ? » te dit si tu te rapproches ou si tu t'éloignes, et ton téléphone te prévient quand une nouvelle photo arrive.
- **Clavier et souris pris en charge**, et les manettes Xbox 360 sont mieux prises en charge.

**Déjà là depuis la 0.9.8 :**
- **La chasse au trésor de la semaine :** une photo mystère par semaine, la même pour tous, sans nom ni position. Trouve l'endroit, vas-y et gagne 50 XP. La réponse apparaît sur la carte la semaine suivante.
- **Chaud ou froid ?** Ton téléphone te dit si tu te rapproches.
- **La couronne de la semaine :** tout le monde repart de zéro le lundi. Le meilleur touriste de la semaine porte une couronne dorée pendant 7 jours, visible par tous, et gagne 5 000 $ en liquide dans le jeu.
- **10 nouvelles poses de selfie**, 16 en tout.
- **10 filtres** pour ta photo de profil : noir, néon, cassette VHS, vision nocturne, radiographie...
- **Changé :** partager un lieu donne maintenant 10 XP, autant que d'en trouver un. Les XP déjà gagnés sont gardés.
- **Corrigé :** sur certains écrans, la photo ne correspondait pas au cadre du viseur.

**Zéro spoil :** marque ta publication comme spoiler pour ne rien gâcher aux autres, ou active « Cacher les spoilers » dans les réglages pour garder chaque lieu secret jusqu'à ce que tu le trouves.

**Notifications :** une alerte discrète quand tu passes près d'un lieu. Tu peux couper le son, ou toutes les notifications, dans les réglages.

**Il te faut :** VISE 0.9.0 ou plus récent, téléchargé uniquement depuis sa page officielle, et une connexion Internet.

**Installation**

1. Ferme le jeu.
2. Télécharge **RIP-Advisor-0.9.9.zip** dans la [dernière version](../../releases/latest).
3. Copie ses dossiers `plugins` et `scripts` dans le dossier où VISE est installé, à côté du `.exe` de ton lanceur. Accepte de fusionner les dossiers.
4. Lance le jeu, charge ta partie, sors ton téléphone et ouvre **RIP Advisor**. Si l'icône manque, sors ton téléphone et appuie sur **F8**.
5. Choisis un pseudo. C'est tout.

**Mise à jour :** mêmes étapes, en remplaçant les fichiers. Ton compte est gardé.

**Bon à savoir :** ton pseudo, ta photo de profil, tes avis, leur position dans le jeu et tes photos sont publics. Les autres joueurs voient aussi les lieux que tu trouves et tes notes. N'utilise donc pas ton vrai nom. Les avis sont écrits par les joueurs : si l'un d'eux pose problème, utilise le bouton Signaler.

**Un souci ?** Donne ta version de VISE, ta carte graphique et ta manette, et joins ton fichier `vise.log`. Avant de le publier, vérifie qu'il ne montre pas ton nom d'utilisateur Windows.

</details>

## Credits

- Fonts: DM Sans and Barlow Condensed (SIL Open Font License, included in the download).
- Some place photos in the images: [gtadb.org](https://map.gtadb.org) and contributors ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), cropped, graded, text added.

Everything here is free. If you enjoy it, you can [buy me a coffee](https://buymeacoffee.com/neuralagent001) ☕

https://www.libertycity.net/user/Neural001/
*Unofficial fan-made parody.*
