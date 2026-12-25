<img src="images/icone.png" width="112" alt="Dossard">

# Dossard

**Record your ski and snowboard runs, then replay them on the trail map.** Free Android app. *Dossard* is French for race bib.

**Enregistre tes descentes à ski et en snowboard, puis rejoue-les sur le plan des pistes.** Application Android gratuite.

### [Download · Télécharger Dossard.apk](https://github.com/babealie-code/Blindspot/raw/main/Dossard.apk)

Version 1.0.3, Android 8 +

[English](#english) | [Français](#français)

---

## English

![Dossard on a phone: live speed, replay on the map, summary of the day and the image to share](images/apercu-en.png)

*Screens drawn with a made-up mountain.*

### What it does

- **Records with the screen off.** Speed, average, max, elevation, slope, lean angle, force and jumps.
- **Finds your runs and lifts by itself**, and names the trails.
- **Replays every run** on the trail map, with every reading at each moment, including where the wind came from.
- **Sums up the day**: runs, vertical, time riding, on lifts and waiting, weather, records.
- **Makes an image of your day** to send to anyone.
- **My location**: your trail and coordinates, to send or to read out to rescuers.
- **Works without a connection** once the trail map is downloaded. Mont-Tremblant comes first; any resort mapped in OpenStreetMap can be added.
- **Keeps your setup**: snowboard stance, or a suggested ski binding setting.

The app is in English or French, depending on the phone's language.

### Install

1. On the Android phone, open this page in Chrome and tap **Download**.
2. Chrome may say the file could be harmful. It says so for apps that don't come from the Play Store. Tap **Download anyway**.
3. Open the file. The first time, Android asks you to allow Chrome to install apps: turn it on, go back, tap **Install**.
4. Open Dossard once with a connection and fill in the profile. The Mont-Tremblant trail map then downloads by itself; if the map servers are busy, it tries again.

When a new version is out, the app says so and gives you the button. It installs over the old one and keeps your days.

### On the mountain

1. Open the app outside, wait for **GPS ready**, tap **Start**.
2. Put the phone in a zipped pocket, against your chest.
3. At the end of the day, keep your finger on **Hold to finish**. If you forget and drive off, the app notices, stops, and leaves the drive out.

### How far to trust the numbers

| Reading | Source | Limit |
|---|---|---|
| Speed | GPS, once per second, slope included | Doubtful readings are discarded. A phone is typically [about 2 km/h off](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12349078/), more at high speed. |
| Elevation, vertical | Barometer and GPS together, corrected for cold air | A few metres. |
| Lean angle | Gyroscope, accelerometer, compass | Your upper body's angle, not the board's edge angle. |
| Jumps | Free-fall time, then impact | At least 0.3 s in the air. |
| Trail | Your track compared with the map | As good as OpenStreetMap is. |
| Weather, wind | Open-Meteo model | An estimate for the area, not a measurement on the trail. |
| Binding setting | ISO 11088 table | A starting value. Have a technician set and test your bindings. |

Maps don't show which trails are open. Calculations are tested on simulated days and checked against a first real day at Tremblant. If a number looks wrong, open the day, tap **Export**, then **Send the readings**.

### Privacy

No account, no ads, no server of ours. Your tracks, profile and setup stay on the phone, and in its Google backup if that's on. The app goes online only to download maps, search for a resort, ask for the weather at the resort (never your track), and check this page for a new version.

---

## Français

![Dossard sur un téléphone : vitesse en direct, replay sur la carte, bilan de la journée et image à partager](images/apercu-fr.png)

*Écrans dessinés avec une montagne inventée.*

### Ce qu'elle fait

- **Enregistre écran éteint.** Vitesse, moyenne, maximum, altitude, pente, inclinaison, force et sauts.
- **Reconnaît seule tes descentes et tes remontées**, et nomme les pistes.
- **Rejoue chaque descente** sur le plan des pistes, avec tous les indicateurs à chaque instant, dont le sens du vent.
- **Résume la journée** : descentes, dénivelé, temps de glisse, de remontée et d'attente, météo, records.
- **Fait une image de ta journée** à envoyer à qui tu veux.
- **Ma position** : ta piste et tes coordonnées, à envoyer ou à lire aux secours.
- **Marche sans réseau** une fois le plan téléchargé. Mont-Tremblant d'abord ; toute station cartographiée dans OpenStreetMap peut s'ajouter.
- **Garde tes réglages** : position des pieds en snowboard, ou serrage proposé pour les fixations de ski.

L'application est en français ou en anglais, selon la langue du téléphone.

### Installer

1. Sur le téléphone Android, ouvre cette page dans Chrome et touche **Télécharger**.
2. Chrome peut dire que le fichier est peut-être dangereux. Il le dit pour les applications qui ne viennent pas du Play Store. Touche **Télécharger quand même**.
3. Ouvre le fichier. La première fois, Android demande d'autoriser Chrome à installer des applications : active, reviens en arrière, touche **Installer**.
4. Ouvre Dossard une fois avec du réseau et remplis le profil. Le plan de Mont-Tremblant se télécharge ensuite tout seul ; si les serveurs de cartes sont occupés, l'application recommence.

Quand une nouvelle version sort, l'application le dit et donne le bouton. Elle s'installe par-dessus l'ancienne et garde tes journées.

### Sur les pistes

1. Ouvre l'application dehors, attends **GPS prêt**, touche **Démarrer**.
2. Range le téléphone dans une poche zippée, contre le buste.
3. En fin de journée, garde le doigt sur **Maintenir pour finir**. Si tu oublies et que tu repars en voiture, l'application s'en aperçoit, s'arrête, et retire le trajet.

### Jusqu'où se fier aux chiffres

| Indicateur | Source | Limite |
|---|---|---|
| Vitesse | GPS, une fois par seconde, pente comprise | Les mesures douteuses sont écartées. Un téléphone se trompe en général [d'environ 2 km/h](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12349078/), davantage à grande vitesse. |
| Altitude, dénivelé | Baromètre et GPS ensemble, corrigés du froid | Quelques mètres. |
| Inclinaison | Gyroscope, accéléromètre, boussole | Angle du buste, pas de la carre. |
| Sauts | Temps de chute libre, puis choc | Au moins 0,3 s en l'air. |
| Piste | Ton trajet comparé au plan | Vaut ce que vaut OpenStreetMap. |
| Météo, vent | Modèle d'Open-Meteo | Estimation du secteur, pas une mesure sur la piste. |
| Serrage des fixations | Tableau ISO 11088 | Valeur de départ. Fais régler et tester tes fixations par un technicien. |

Les plans ne disent pas quelles pistes sont ouvertes. Les calculs sont testés sur des journées simulées et vérifiés sur une première vraie journée à Tremblant. Si un chiffre semble faux, ouvre la journée, touche **Exporter**, puis **Envoyer les mesures**.

### Vie privée

Aucun compte, aucune publicité, aucun serveur à nous. Tes trajets, ton profil et tes réglages restent sur le téléphone, et dans sa sauvegarde Google si elle est active. L'application n'utilise le réseau que pour télécharger les plans, chercher une station, demander la météo de la station (jamais ton trajet) et vérifier sur cette page si une nouvelle version est sortie.

---

## Credits · Crédits

Trails: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL. Terrain: Terrain Tiles (Mapzen), from SRTM, Natural Resources Canada and other public sources. Weather: [Open-Meteo.com](https://open-meteo.com/), CC BY 4.0. Typeface: Barlow, OFL.

Independent personal project, not affiliated with Tremblant or any other resort. Projet personnel indépendant, sans lien avec Tremblant ni aucune autre station.
