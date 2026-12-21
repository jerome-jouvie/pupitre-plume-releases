# Pupitre Plume

[English](#english) · [Français](#français)

## English

**Pupitre Plume** — Compose, edit and listen to your Guitar Pro tablatures

[Support Pupitre Plume on Patreon](https://www.patreon.com/c/jerome_jouvie)

**Version 0.6.0** — [Download](https://github.com/jerome-jouvie/pupitre-plume-releases/releases/tag/v0.6.0)

### About

Pupitre Plume is a standalone Guitar Pro tablature composer and editor, extracted from Pupitre's built-in composer so you can write, edit and listen to tabs without needing a full score library.

- **Compose and edit Guitar Pro tabs**: Create blank `.gp` tablatures or open existing scores (`.gp`, `.gpx`, `.gp5`, `.gp4`, `.gp3`, `.mxl`) with an editable vector tablature view, double-marker cursor, direct fret entry and context menu.
- **Full rhythm and technique toolkit**: Manage tracks, tuning presets, capo, searchable General MIDI instruments, voices (`V1`–`V4`), bar structure (time signature, tempo, repeats, volta, double bar), rhythm (whole to 128th, dotted, tuplets, rests, ties) and guitar techniques (dead/ghost/let ring/palm mute, hammer-on/pull-off, slides, bend curve editor, vibrato, trill, harmonics, left-hand fingering, dynamics, strum direction, grace notes, beat text).
- **Automatic local drafts**: Every edit is saved automatically as a local draft, with an in-progress draft launcher and an explicit "Discard draft" action. Existing `.gp` files are never overwritten unless you explicitly save.
- **Built-in audio playback**: Listen to your tablature directly with the integrated sound synthesizer (`rustysynth`).

Available in English and French, with a light and a dark theme, Pupitre Plume runs on Linux, Windows and macOS.

#### First launch on Windows

The installer and program are not signed with a paid code-signing certificate, so Windows Defender SmartScreen shows a warning the first time you run them. Click *More info* and then *Run anyway* — [see the illustrated guide on Patreon](https://www.patreon.com/jerome_jouvie/posts/pupitre-how-to-175537692).

#### First launch on macOS

The application is not notarised by Apple (that needs a paid developer account), so macOS blocks a copy downloaded with a browser the first time. Open *System Settings → Privacy & Security* and choose *Open Anyway*, or run `xattr -dr com.apple.quarantine "/Applications/Pupitre Plume.app"` in a terminal once — [see the illustrated guide on Patreon](https://www.patreon.com/jerome_jouvie/posts/how-to-run-on-176178226).

### Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/en-dark/01-editeur.webp"><img alt="The Guitar Pro tablature editor" src="screenshots/en-dark/01-editeur.webp" width="400"></a><br>
      <sub>The Guitar Pro tablature editor</sub>
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/en-dark/02-edition-bend.webp"><img alt="Note editing and bend curve editor" src="screenshots/en-dark/02-edition-bend.webp" width="400"></a><br>
      <sub>Note editing and bend curve editor</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/en-dark/03-brouillons.webp"><img alt="Local drafts launcher" src="screenshots/en-dark/03-brouillons.webp" width="400"></a><br>
      <sub>Local drafts launcher</sub>
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/en-dark/04-swing-blues.webp"><img alt="Blues swing / triplet feel indicator" src="screenshots/en-dark/04-swing-blues.webp" width="400"></a><br>
      <sub>Blues swing / triplet feel indicator</sub>
    </td>
  </tr>
</table>

### Changelog

#### 0.6.0 - 2026-12-21

**Features**

- Drop a Guitar Pro file on the window to open it.

**Improvements**

- Updates: when a new release is available for your installation, Pupitre Plume now downloads it automatically in the background (and applies self-replacing updates right away, offering a one-click "Restart" button), and standalone Linux binaries run from your home folder are recognized for automatic updates without needing `portable.txt`.

**Fixes**

- Deleting a draft no longer opens an empty tablature when it was the last one.
- Tablature rendering: a note played by two voices at once (a head shared by an up stem and a down stem) now shows in the active voice's ink, on the tablature and on the staff, instead of looking dimmed.

#### 0.5.0 - 2026-12-13

**Features**

- **Tablature + Notation** display mode (**♪ Notation** button): shows a 5-line standard musical staff above the tablature (clef, key signature, accidentals, dead-note `×` heads, parenthesized tied notes at held bend pitch, bend chevrons and virtual bend notes, ties, H/P slurs, slides, stems, beams, and tuplets); clicking the standard staff selects the matching tablature string and frames the note on both staves.
- Playback starts from the selected bar, and `Shift+click` selects a bar range (riff) to play or loop.

- Tablature composer and editor: create blank Guitar Pro (`.gp`) tablatures or open existing scores (`.gp`, `.gpx`, `.gp5`, `.gp4`, `.gp3`, `.mxl`) with an editable vector tablature view, double-marker cursor, direct fret entry, context menu, and non-blocking bar rhythm completeness indicator.
- Left tool panel: manage tracks, tuning presets, capo, searchable GM instrument list, voices (`V1`–`V4`), bar structure (meter, tempo, repeats, volta, double bar), rhythm (whole to 128th, dotted, tuplets, rests, ties), techniques (dead/ghost/let ring/palm mute, hammer-on/pull-off, slides, bend curve editor, vibrato, trill, harmonics, left-hand fingering, dynamic dropdown, strum direction, grace note fret, beat text), and inline score metadata.
- Automatic drafts & explicit save: edits are saved automatically as local drafts with an in-progress draft launcher and an explicit "Discard draft" action; existing `.gp` files are never overwritten unless you explicitly save.
- Standalone desktop and browser app: native sound playback (`rustysynth`), theme and language settings menu, About dialog, automatic update check/download/install with restart offer, and WebAssembly browser version.

**Improvements**

- Remember the last opened or saved folder in file dialogs.

## Français

**Pupitre Plume** — Composez, éditez et écoutez vos tablatures Guitar Pro

[Soutenir Pupitre Plume sur Patreon](https://www.patreon.com/c/jerome_jouvie)

**Version 0.6.0** — [Télécharger](https://github.com/jerome-jouvie/pupitre-plume-releases/releases/tag/v0.6.0)

### Présentation

Pupitre Plume est un compositeur et éditeur autonome de tablatures Guitar Pro, issu du compositeur intégré à Pupitre, pour écrire, modifier et écouter vos tablatures sans avoir besoin d'une bibliothèque complète.

- **Composer et éditer des tablatures Guitar Pro** : Créez des tablatures `.gp` vierges ou ouvrez des partitions existantes (`.gp`, `.gpx`, `.gp5`, `.gp4`, `.gp3`, `.mxl`) avec un affichage vectoriel éditable, un curseur à double repère, la saisie directe des frettes et un menu contextuel.
- **Boîte à outils rythmique et technique complète** : Gérez les pistes, les accordages prédéfinis, le capodastre, la liste filtrable d'instruments MIDI, les voix (`V1`–`V4`), la structure des mesures (signature, tempo, reprises, volta, double barre), le rythme (ronde à 128e, pointée, n-olets, silences, liaisons) et les techniques (note morte/fantôme/let ring/palm mute, hammer-on/pull-off, slides, éditeur de courbe de bend, vibrato, trille, harmoniques, doigté main gauche, nuances, sens de grattage, appoggiature, texte du temps).
- **Brouillons locaux automatiques** : Vos modifications sont enregistrées automatiquement en brouillon local, avec un écran d'accueil listant les brouillons en cours et une action « Ignorer le brouillon ». Les fichiers `.gp` existants ne sont jamais modifiés sans sauvegarde explicite.
- **Lecture audio intégrée** : Écoutez directement votre tablature grâce au synthétiseur intégré (`rustysynth`).

Disponible en français et en anglais, avec un thème clair et un thème sombre, Pupitre Plume fonctionne sous Linux, Windows et macOS.

#### Premier lancement sous Windows

L'installeur et le programme ne sont pas signés avec un certificat payant : Windows Defender SmartScreen affiche donc un avertissement au premier lancement. Cliquez sur *Informations complémentaires* puis sur *Exécuter quand même* — [voir le guide illustré sur Patreon](https://www.patreon.com/jerome_jouvie/posts/pupitre-how-to-175537692).

#### Premier lancement sous macOS

L’application n’est pas notarisée par Apple (cela demande un compte développeur payant) : macOS bloque donc une copie téléchargée avec un navigateur la première fois. Ouvrez *Réglages Système → Confidentialité et sécurité* et choisissez *Ouvrir quand même*, ou lancez une fois `xattr -dr com.apple.quarantine "/Applications/Pupitre Plume.app"` dans un terminal — [voir le guide illustré sur Patreon](https://www.patreon.com/jerome_jouvie/posts/how-to-run-on-176178226).

### Captures d'écran

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/fr-clair/01-editeur.webp"><img alt="L&#x27;éditeur de tablatures Guitar Pro" src="screenshots/fr-clair/01-editeur.webp" width="400"></a><br>
      <sub>L'éditeur de tablatures Guitar Pro</sub>
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/fr-clair/02-edition-bend.webp"><img alt="Édition d&#x27;une note et courbe de bend" src="screenshots/fr-clair/02-edition-bend.webp" width="400"></a><br>
      <sub>Édition d'une note et courbe de bend</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="screenshots/fr-clair/03-brouillons.webp"><img alt="Écran d&#x27;accueil des brouillons locaux" src="screenshots/fr-clair/03-brouillons.webp" width="400"></a><br>
      <sub>Écran d'accueil des brouillons locaux</sub>
    </td>
    <td width="50%" valign="top">
      <a href="screenshots/fr-clair/04-swing-blues.webp"><img alt="Indicateur de swing / triolet blues" src="screenshots/fr-clair/04-swing-blues.webp" width="400"></a><br>
      <sub>Indicateur de swing / triolet blues</sub>
    </td>
  </tr>
</table>

### Journal des changements

#### 0.6.0 - 2026-12-21

**Fonctionnalités**

- Déposez un fichier Guitar Pro sur la fenêtre pour l'ouvrir.

**Améliorations**

- Mises à jour : lorsqu'une nouvelle version est disponible pour votre installation, Pupitre Plume la télécharge désormais automatiquement en arrière-plan (et applique directement les mises à jour sur les binaires autonomes en proposant un bouton « Redémarrer » en un clic), et les binaires Linux autonomes lancés depuis votre dossier personnel sont reconnus pour la mise à jour automatique sans nécessiter `portable.txt`.

**Correctifs**

- Supprimer un brouillon n'ouvre plus une tablature vide quand c'était le dernier.
- Rendu des tablatures : une note jouée par deux voix à la fois (une tête partagée par une hampe montante et une hampe descendante) s'affiche désormais avec l'encre de la voix active, sur la tablature comme sur la portée, au lieu de paraître grisée.

#### 0.5.0 - 2026-12-13

**Fonctionnalités**

- Affichage **Tablature + Partition** (bouton **♪ Partition**) : affiche la portée musicale standard à 5 lignes au-dessus de la tablature (clé, armure, altérations, notes mortes `×`, notes liées entre parenthèses à hauteur bendée, chevrons et notes virtuelles de bend, liaisons, H/P, slides, hampes, ligatures et triolets) ; cliquer sur la portée standard sélectionne la corde associée et encadre la note sur les deux portées.
- Lecture depuis la mesure sélectionnée et sélection d'un intervalle de mesures (riff) par `Maj+clic` pour le lire ou le boucler.

- Compositeur et éditeur de tablatures : créez des tablatures Guitar Pro (`.gp`) vierges ou ouvrez des partitions existantes (`.gp`, `.gpx`, `.gp5`, `.gp4`, `.gp3`, `.mxl`) avec affichage vectoriel éditable, curseur à double repère, saisie directe des frettes, menu contextuel et indicateur non bloquant de remplissage rythmique.
- Panneau d'outils à gauche : gestion des pistes, accordages prédéfinis, capodastre, liste filtrable d'instruments MIDI, voix (`V1`–`V4`), mesure et structure (signature, tempo, reprises, volta, double barre), rythme (ronde à 128e, pointée, n-olets, silences, liaisons), techniques (note morte/fantôme/let ring/palm mute, hammer-on/pull-off, slides, éditeur de courbe de bend, vibrato, trille, harmoniques, doigté main gauche, sélecteur de nuance, sens de grattage, frette d'appoggiature, texte du temps) et métadonnées en ligne.
- Brouillons automatiques et sauvegarde explicite : les modifications sont enregistrées automatiquement en brouillon local avec un écran d'accueil listant les brouillons en cours et une action « Ignorer le brouillon » ; les fichiers `.gp` existants ne sont jamais modifiés sans action explicite de sauvegarde.
- Application autonome bureau et navigateur : lecture audio intégrée (`rustysynth`), menu Paramètres (thème et langue), fenêtre À propos, recherche, téléchargement et installation automatiques des mises à jour avec proposition de redémarrage, et version navigateur WebAssembly.

**Améliorations**

- Mémorisation du dernier dossier ouvert ou enregistré dans les sélecteurs de fichiers.
