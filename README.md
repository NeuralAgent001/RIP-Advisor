# RIP Advisor

![RIP Advisor: places to see before you die](images/banner.jpg)

**The first connected social network for single player (working with VISE)**

You play alone. You are no longer the only one there.

RIP Advisor puts a real online community inside your character's phone. Find a secret spot, some loot or anything else worth the detour, take a photo, leave a terrible review: it goes live right away. Other players open it on their own phone, set their GPS, go there and rate it in skulls.

**Tired of interactive map websites?** You don't need them anymore. It's all in your phone now.

No multiplayer, no lobby, nobody blowing up your car. Your story stays yours. Only the discoveries are shared.

*Join 300 explorers. Most of them are fine.*

### [⬇️ Download the latest version](../../releases/latest)

## 🎬 Trailer

https://github.com/user-attachments/assets/a406ca5d-ac69-4286-9956-42cb9fdb60ab

## 🔧 Fixed in 1.0.1

- On some runners, such as Darner and Larp More Better, PS4 and PS5 controllers could do nothing in the app, and buttons could open other phone apps behind it. The controls now work there too.

## 🆕 New in 1.0

![GeoGhostr: five photos taken by players, find each one on the map](images/new-geoghostr.jpg)

**GeoGhostr, the mini-game.** Too lazy to go outside? Five photos taken by other players: find each one on the map. The closer you are, the more points you get, up to 5,000. The best scores of the week are ranked, and good answers earn XP.

| Read the signs | Leave a message |
|---|---|
| ![A sign on the beach: 128 tourists came here, 127 regret it](images/new-signs.jpg) | ![The back of the sign and the message page on the phone](images/new-messages.jpg) |
| Near the places you have found or shared, a small sign now counts the tourists who came. | Pick a phrase and a word, one message per place. The next visitors read it on the back of the sign and in the app. |

**Good to know about the signs**

- **No collision.** You walk and drive right through them.
- **Never during the game's missions.** They come back afterwards.
- **Some indoor places have none.** The sign may not appear there.
- **You can turn them off.** "Signs and messages", in the app's settings.

**Changed**

- GeoGhostr has its own tab, **Ghostr**. Your **Bucket list** is now at the top right of your Profile.

**Fixed**

- On some launches, the app could stay off the phone screen. It now tries again every time you open it.
- With a lot of mods installed, RIP Advisor could fail to start, or keep another mod from starting. It now takes far less room in VISE.

## 📱 How it works

| Find it, share it | Someone takes the bait |
|---|---|
| ![Sharing a secret spot from the phone](images/share.jpg) | ![Opening another player's place](images/visit.jpg) |

| Get a heads-up nearby | Give your verdict |
|---|---|
| ![Notification near a place](images/notification.jpg) | ![Rating a place in skulls](images/verdict.jpg) |

## 💀 What's inside

| Every place, on a map | A treasure hunt every week |
|---|---|
| ![The map of shared places, inside the phone](images/new-map.jpg) | ![The weekly treasure hunt: look at the mystery photo, search for the place, win 50 XP](images/new-mystery.jpg) |

| A crown to win | Your face, sadly |
|---|---|
| ![The race of the week: a golden crown and $5,000 for the winner](images/new-crown.jpg) | ![Selfie poses and filters](images/new-selfies.jpg) |

- **Share a secret spot, some loot or anything else.** Take a photo with the phone, write a title and a review, pick one of 10 categories. Out of ideas? Use a ready-made message.
- **Go and see.** Set the GPS to any place, go there and it counts as found. Then rate it, from 0 to 5 skulls. You can only rate places you have actually been to.
- **Weekly treasure hunt.** One mystery photo, no name, no location. Everyone who finds the place wins 50 XP, and your phone tells you if you are getting warmer or colder.
- **Crown of the week.** Everyone starts from zero on Monday. The best tourist wears a golden crown for 7 days and wins $5,000 in the game.
- **World leaderboard.** Earn XP for every place you find or share, and climb the ranking.
- **Activity feed and profile pictures.** Know who survived your places, and put a face on the culprits. 16 poses, 10 filters.
- **Discreet notifications** near a place you have not found yet. The sound, or the whole thing, can be turned off.
- **No spoilers, both ways.** Mark your own post as a spoiler, or turn on "Hide the spoilers" to keep every place secret until you find it.
- **4 languages**: English, French, Spanish and Italian, with a Translate button on reviews.
- **Keyboard, mouse, Xbox and PlayStation controllers** (Xbox 360 to Series, PS4 / PS5), metres or feet, following your game settings.

## ⚙️ Installation

**You need** VISE 0.9.0 or newer, downloaded from its official page only, and an Internet connection.

1. Close the game.
2. Download **RIP-Advisor-1.0.1.zip** from the [latest release](../../releases/latest).
3. Copy its `plugins` and `scripts` folders into the folder where VISE is installed, next to your runner's `.exe`. Accept to merge the folders.
4. Start the game, load your save, take out your phone and open **RIP Advisor**. If the icon is missing, take out your phone and press **F8**.
5. Choose a nickname. That's it.

**Updating?** Same steps, and replace the files when asked. Your account is kept.

**Uninstalling?** Close the game and delete `plugins/rip-advisor.asi`, `plugins/rip-advisor.ini`, `scripts/rip_advisor.luau`, the `scripts/rip_advisor` folder and the `scripts/lib/rip_advisor_*.luau` files.

Version 1.0 was played in-game on VISE 1.2.1. Version 1.0.1 only changes how the controls are read; a player confirmed the fix on Darner.

## 🔎 Good to know

- **What is public:** your nickname, your profile picture, your reviews, your messages, their location in the game and the photos you attach. Other players also see which places you find and how you rate them. Do not use your real name.
- **What is sent:** photos only show the game. There is no e-mail and no password. Your IP address is only used, in scrambled form, to limit how many accounts are created per day.
- **Content is written by players** and is not checked before it appears. If something is out of line, use the Report button so it can be moderated.
- **What it does in the game:** the plugin works in the running game's memory to draw the app on the phone, show the signs and know when a mission starts. It never changes the game's files. On a game version it does not know, the signs do not appear.
- **Your account lives on your PC**, in `%LOCALAPPDATA%\RIPAdvisor`. If you delete that folder, the account cannot be recovered. You can delete your account and everything you posted from the app's settings.

**Something wrong?** Tell me your VISE version, your graphics card, your controller if it is involved and what happened, and attach your `vise.log` file (it is next to your runner's `.exe`). Before posting it publicly, check that it does not show your Windows user name.

<details>
<summary><b>Previous updates</b></summary>

**0.9.9**

- **Treasure hunt:** "Hot or cold?" tells you if you are getting warmer or colder, and your phone tells you when a new photo arrives.
- **Keyboard & mouse support** and better Xbox 360 controller support.

**0.9.8**

- **The weekly treasure hunt.** One mystery photo a week, the same for everyone. The first three to find it are shown to everyone, and the answer appears on the map the week after.
- **Crown of the week**, with $5,000 in the game for the winner.
- **10 new selfie poses**, 16 in total, and **10 filters** for your profile picture.
- **Changed:** sharing a place gives 10 XP, the same as finding one.
- **Fixed:** on some screens, photos did not match the frame of the viewfinder.

**0.9.7**

https://github.com/user-attachments/assets/edacb665-b55a-443e-93bd-2fbe73881368

- **The map is in your phone:** zoom, filter by category, pick a pin, set the GPS.
- **Activity:** see who found or rated your places.
- **Profile pictures**, photos four times more detailed, and a full-screen view with zoom.

</details>

<details>
<summary><b>🇫🇷 En français</b></summary>

**Le premier réseau social connecté du jeu solo.** Trouve un lieu secret, du butin ou n'importe quoi d'autre qui vaut le détour, prends une photo, laisse un avis épouvantable : il est en ligne tout de suite. Les autres joueurs mettent le GPS, vont voir sur place et le notent en têtes de mort.

**Marre des sites de cartes interactives ?** Plus besoin, tout est dans ton téléphone.

**Corrigé dans la 1.0.1**

- Sur certains lanceurs, comme Darner et Larp More Better, les manettes PS4 et PS5 pouvaient ne rien faire dans l'appli, et les boutons pouvaient ouvrir d'autres applis du téléphone derrière. Les commandes y marchent maintenant.

**Nouveau dans la 1.0**

- **GeoGhostr, le mini-jeu.** La flemme de sortir ? Cinq photos prises par d'autres joueurs : retrouve chaque endroit sur la carte. Plus tu es près, plus tu marques, jusqu'à 5 000 points. Les meilleurs scores de la semaine sont classés, et les bonnes réponses donnent de l'XP.
- **Des panneaux dans le monde.** Près des lieux que tu as trouvés ou partagés, un petit panneau compte les touristes passés par là.
- **Laisse un message.** Choisis une phrase et un mot, un message par lieu. Les visiteurs suivants le lisent au dos du panneau et dans l'appli.

**Bon à savoir sur les panneaux**

- **Sans collision :** on passe au travers, à pied comme en voiture.
- **Jamais pendant les missions du jeu.** Ils reviennent après.
- **Pour certains lieux en intérieur,** le panneau peut ne pas apparaître.
- **Désactivables :** « Panneaux et messages », dans les réglages de l'appli.

**Changé**

- GeoGhostr a son propre onglet, **Ghostr**. Tes **Favoris** sont maintenant en haut à droite du Profil.

**Corrigé**

- À certains lancements, l'appli pouvait ne pas s'afficher sur l'écran du téléphone. Elle réessaie maintenant à chaque ouverture.
- Avec beaucoup de mods installés, RIP Advisor pouvait ne pas démarrer, ou empêcher un autre mod de démarrer. Il prend maintenant beaucoup moins de place dans VISE.

**Et toujours :** la carte de tous les lieux partagés, la chasse au trésor de la semaine (50 XP), la couronne du meilleur touriste (5 000 $ dans le jeu), le classement mondial, 16 poses et 10 filtres pour ta photo de profil, zéro spoil si tu le demandes, clavier, souris et manettes Xbox et PlayStation.

**Installation**

Il te faut VISE 0.9.0 ou plus récent, téléchargé uniquement depuis sa page officielle, et une connexion Internet.

1. Ferme le jeu.
2. Télécharge **RIP-Advisor-1.0.1.zip** dans la [dernière version](../../releases/latest).
3. Copie ses dossiers `plugins` et `scripts` dans le dossier où VISE est installé, à côté du `.exe` de ton lanceur. Accepte de fusionner les dossiers.
4. Lance le jeu, charge ta partie, sors ton téléphone et ouvre **RIP Advisor**. Si l'icône manque, sors ton téléphone et appuie sur **F8**.
5. Choisis un pseudo. C'est tout.

**Mise à jour :** mêmes étapes, en remplaçant les fichiers. Ton compte est gardé.

**Bon à savoir :** ton pseudo, ta photo de profil, tes avis, tes messages, leur position dans le jeu et tes photos sont publics. Les autres joueurs voient aussi les lieux que tu trouves et tes notes. N'utilise donc pas ton vrai nom. Les avis sont écrits par les joueurs : si l'un d'eux pose problème, utilise le bouton Signaler. Le plugin agit dans la mémoire du jeu en marche pour dessiner l'appli sur le téléphone, afficher les panneaux et savoir quand une mission commence. Il ne modifie jamais les fichiers du jeu. Sur une version du jeu qu'il ne connaît pas, les panneaux n'apparaissent pas.

**Un souci ?** Donne ta version de VISE, ta carte graphique et ta manette, et joins ton fichier `vise.log`. Avant de le publier, vérifie qu'il ne montre pas ton nom d'utilisateur Windows.

</details>

---

Everything here is free. If you enjoy it, you can [buy me a coffee](https://buymeacoffee.com/neuralagent001) ☕

https://www.libertycity.net/user/Neural001/

*Unofficial fan-made parody.*
