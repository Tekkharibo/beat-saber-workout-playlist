🇬🇧 [English](README.md) · 🇫🇷 Français

# 🎵 Beat Saber Workout Playlist Generator — une playlist sport qui s'adapte à ta progression

Une playlist Beat Saber **régénérée automatiquement après chaque séance de sport**, à partir de tes vrais résultats sur BeatLeader.

**👉 [Ouvrir le configurateur](https://tekkharibo.github.io/beat-saber-workout-playlist/configurateur/)** — réponds à quelques questions, récupère ton prompt prêt à l'emploi.

Un agent Claude lit tes essais (réussis comme ratés), applique des règles simples (compteur de séances, passage à un niveau objectif quand une map est en full combo, rotation, découverte musicale), puis met à jour une playlist BeatSaver synchronisée dans le jeu. Tu reçois en plus un petit bilan de ta séance sur ton téléphone.

> Pas de serveur, pas de compte développeur : juste Claude, une tâche programmée et ton navigateur.

![Aperçu de la playlist dans le jeu](images/apercu-jeu.png)

---

## Sommaire

- [Pourquoi ce projet](#pourquoi-ce-projet)
- [Comment ça marche](#comment-ça-marche)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Les règles de la playlist](#les-règles-de-la-playlist)
- [Comment les maps sont choisies](#comment-les-maps-sont-choisies)
- [Lire la playlist dans le jeu](#lire-la-playlist-dans-le-jeu)
- [Le bilan de séance](#le-bilan-de-séance)
- [Personnaliser](#personnaliser)
- [Limites connues](#limites-connues)
- [Pistes d'évolution](#pistes-dévolution)

---

## Pourquoi ce projet

Beat Saber est un excellent cardio, mais deux choses cassent vite une séance de sport :

- **Le temps perdu dans les menus** à chercher la prochaine map : le cœur redescend.
- **Une playlist figée** : soit trop facile au bout de quelques séances, soit des maps trop dures qui s'enchaînent en échec.

L'idée : une séance structurée comme un entraînement (échauffement, cœur, effort, retour au calme), qui **évolue toute seule** selon tes résultats. Tu lances la playlist, tu joues, c'est tout.

Quelques résultats après trois semaines d'utilisation, sur un joueur qui travaille en Hard avec l'Expert pour objectif :

| | Semaine 1 | Semaine 4 |
|---|---|---|
| Fréquence cardiaque moyenne | 129 bpm | 152 bpm |
| Temps en zone 3 et plus | ~30 % | ~80 % |
| Calories actives par minute | 8,5 | 10,6 |
| Erreurs par map en Hard | ~8 | ~4 |

![Séance enregistrée sur l'Apple Watch](images/seance-watch.png)

---

## Comment ça marche

```
   Tu joues ta séance (playlist synchronisée dans le jeu)
                      │
                      ▼
        BeatLeader enregistre tes essais
                      │
                      ▼
   Tâche programmée Claude (deux passages par jour)
     1. Une séance de sport a-t-elle eu lieu ?  ── non ──▶ stop, rien ne change
                      │ oui
     2. Bilan de la séance (FC, records, erreurs, conseil)
     3. Application des règles (compteurs, objectifs, sorties…)
     4. Choix des nouvelles maps selon tes goûts
     5. Mise à jour de la playlist et de sa description sur BeatSaver
                      │
                      ▼
   Notification sur ton téléphone + playlist prête pour la prochaine fois
```

- **BeatLeader** sert de source de données : il enregistre tous tes essais, y compris les échecs et les abandons, quand tu es connecté à ton compte.
- **BeatSaver** héberge la playlist. Le jeu la récupère automatiquement grâce au mod de gestion des playlists.
- **Claude** pilote le tout via une **tâche programmée** et l'extension **Claude in Chrome**, qui utilise tes sessions déjà ouvertes dans ton navigateur.
- **La description de la playlist sert de mémoire** : compteurs, objectifs, avertissements… Elle est lisible dans le jeu, et tu peux la modifier à la main.

---

## Prérequis

**Côté jeu**
- Beat Saber moddé (testé sur Quest 3 en standalone, version 1.40).
- Le mod **BeatLeader**, pour enregistrer tes scores et tes essais.
- Un gestionnaire de playlists qui synchronise les playlists BeatSaver (par exemple **PlaylistManager**).

**Côté comptes**
- Un compte **BeatLeader** relié à ton profil joueur.
- Un compte **BeatSaver**.

**Côté Claude**
- Un abonnement Claude avec les **tâches programmées**.
- L'extension **Claude in Chrome**, installée sur un ordinateur allumé aux heures de passage de la tâche.
- Dans ce Chrome : être **connecté à BeatLeader et à BeatSaver**.

**Optionnel**
- Une montre connectée pour suivre ton cardio. La tâche ne l'utilise pas, c'est juste pour toi.

---

## Installation

### 1. Créer ta playlist de séance sur BeatSaver

Sur [beatsaver.com](https://beatsaver.com), connecte-toi et crée **une seule** playlist, vide : ce sera ta playlist de séance. Note son **identifiant**, c'est le nombre à la fin de son adresse (`beatsaver.com/playlists/1234567`).

Crée aussi, à la main, les deux listes que tu pourras modifier toi-même (voir [les règles](#les-règles-de-la-playlist)) : **Exclues** et **Favorites**, en privé. Note leurs identifiants : tu les saisiras dans le configurateur (champs optionnels ; si un identifiant renseigné est introuvable, la tâche s'arrête et te prévient au lieu de l'ignorer). BeatSaver exige une **image de couverture** et une **vérification anti-robot** à la création : c'est pour ça que la tâche ne peut pas les créer elle-même.

![Création de la playlist sur BeatSaver](images/beatsaver-creation.png)

### 2. (Optionnel) Une playlist d'inspiration

Si tu as déjà une playlist de maps que tu aimes, note son identifiant. Claude s'en servira pour comprendre tes goûts : artistes, genres, mappers.

### 3. Récupérer tes identifiants

| Information | Où la trouver |
|---|---|
| Identifiant BeatLeader | L'adresse de ton profil : `beatleader.com/u/<identifiant>` |
| Pseudo BeatLeader | Ton pseudo affiché sur le profil |
| Identifiant de ton compte BeatSaver | Ta page de profil BeatSaver |

### 4. Synchroniser la playlist dans le jeu

Dans le jeu, abonne-toi à ta playlist de séance via ton gestionnaire de playlists, pour qu'elle se mette à jour automatiquement à chaque lancement.

### 5. Générer ton prompt avec le configurateur

Ouvre le **[configurateur](configurateur/index.html)** ([version en ligne](https://tekkharibo.github.io/beat-saber-workout-playlist/configurateur/)). Il est disponible en français, anglais, espagnol, italien, allemand et portugais.

Réponds aux questions : identifiants, styles aimés et à éviter (à cocher ou en texte libre), artistes, **niveau de travail** et **niveau objectif**, nombre de séances par map, nombre d'objectifs, durée de séance, horaires de passage et options. Tout reste dans ton navigateur, rien n'est envoyé nulle part.

![Le configurateur](images/configurateur-fr.png)

Il génère le prompt complet, prêt à copier ou à télécharger. Le prompt est rédigé en anglais pour fonctionner partout, mais les messages et la description de la playlist sont écrits dans la langue que tu as choisie.

Ensuite, dans Claude, écris la phrase que le configurateur te propose, par exemple *« Crée une tâche programmée avec ce prompt, tous les jours à 14 h 37 et 21 h 37 »*, puis colle le prompt.

### 6. Premier lancement

Lance la tâche à la main une première fois depuis la liste de tes tâches programmées. Elle génère ta première playlist.

---

## Les règles de la playlist

> **Toutes les valeurs de cette section sont des exemples** : celles d'un joueur qui fait des séances d'une heure, travaille en Hard et vise l'Expert. Durée de séance, niveaux, nombre de séances par map, nombre d'objectifs, horaires… tout se règle dans le configurateur.

### Tes deux niveaux

- **Niveau de travail** : la difficulté de la plupart des maps de tes séances (par exemple Hard).
- **Niveau objectif** : la difficulté vers laquelle une map passe quand tu l'as réussie en full combo (par exemple Expert).

Tu peux combiner comme tu veux : Normal → Hard, Hard → Expert, Normal → Expert… ou **pas d'objectif** du tout. Dans ce cas, une map réussie en full combo sort simplement de la playlist.

![Réglage des niveaux et de la rotation](images/configurateur-niveaux-fr.png)

### Structure d'une séance (exemple pour 1 h, menus compris)

| Phase | Part de la séance | Tempo | Contenu |
|---|---|---|---|
| 🔥 Échauffement | ~1/6 | 100-130 BPM | Maps connues + 1 découverte |
| 💪 Cœur, 1re partie | 2 maps | 140-150 BPM | — |
| 🎯 Bloc objectifs | quelques maps | — | Maps au niveau objectif (2 max par défaut) |
| 💪 Cœur, 2e partie | le reste du cœur | 140-150 BPM | Dont la map ranked ⭐ |
| 🚀 Montée | ~30 % max | 170+ BPM | Niveau de travail uniquement |
| 😌 Retour au calme | 1 map | lent | — |

> **Pourquoi les objectifs au milieu ?** En fin de séance, la fatigue faisait échouer presque tous les essais au niveau supérieur avant 40 secondes. Placés vers 15-20 minutes, quand on est chaud mais encore frais, ils passent beaucoup mieux, et la fréquence cardiaque reste haute.

### Le cycle de vie d'une map

```
  Nouvelle map (0/5)
        │  jouée pendant une séance : +1
        ▼
  ┌─ FC au niveau de travail ? ── oui ──▶ passe au niveau objectif 🎯 (si une place est libre)
  │                                          │
  │                                          ├─ FC au niveau objectif ──▶ sortie ✅
  │                                          ├─ jamais terminée ────────▶ sortie définitive
  │                                          └─ trop d'erreurs ×2 ──────▶ sortie définitive
  │
  ├─ jamais terminée / trop d'erreurs ×2 ──▶ mise en pause (3 semaines)
  └─ 5/5 sans FC ──▶ mise en pause (peut revenir après 3 semaines)
```

**En détail :**

1. **Compteur de séances** (5 par défaut) : il n'avance que si la map a vraiment été jouée pendant une séance de sport.
2. **Full combo au niveau de travail** : la map passe au niveau objectif, dans la limite du **nombre d'objectifs simultanés** (2 par défaut). Sinon, elle sort.
3. **Full combo au niveau objectif** : objectif atteint, la map sort.
4. **Porte de sortie**, pour toutes les maps (sauf la découverte et les favorites) :
   - Jamais terminée pendant une séance : elle sort tout de suite.
   - Terminée avec trop d'erreurs : elle prend un ⚠️, puis sort si ça se reproduit à la séance suivante.
   - **Seuil d'erreurs** = 2,5 % des notes de la map (minimum 15). Une map dense a donc droit à plus d'erreurs qu'une map légère.
   - Une map au niveau de travail sortie ainsi est mise en pause (elle peut revenir après 3 semaines). Un objectif sorti ainsi ne revient jamais : il ne redescend pas au niveau de travail, puisqu'il y est déjà en full combo.
5. **Durée de vie** : à la fin de son compteur sans full combo, la map est mise en pause, et peut revenir après 3 semaines sans y avoir joué.
6. **Favorites ♥** : elles restent dans la playlist, sans compteur, jusqu'au full combo.
7. **Exclues 🚫** : elles ne sont jamais ajoutées, et sont retirées si elles sont déjà dans la playlist.
8. **Ranked ⭐** (option) : une map ranked BeatLeader par séance, proche de ton niveau en étoiles, pour gagner des points de performance (pp).
9. **Découverte 🎧** (option) : une map hors de tes styles habituels (J-pop, electro swing, latino, rock…), avec un genre différent à chaque fois. Elle est remplacée à chaque mise à jour, full combo ou pas.

### Détection d'une séance de sport

Pour ne pas confondre le sport et le jeu loisir, une **séance de sport** = au moins **6 maps différentes de la playlist** jouées en moins de 2 h (réglable). Tout le reste est ignoré : maps hors playlist, parties tranquilles le soir…

La tâche attend aussi **45 minutes sans nouvel essai** avant de traiter une séance, pour être sûre qu'elle est terminée.

---

## Comment les maps sont choisies

Pour chaque place à remplir, Claude cherche sur BeatSaver une map qui coche toutes ces cases :

| Critère | Pourquoi |
|---|---|
| **Curated** sur BeatSaver | Maps vérifiées par l'équipe de curation : mapping propre et jouable |
| **Bien notée** (tri par note des joueurs) | Limite les maps décevantes |
| **Dans tes goûts** | Styles aimés, artistes et mappers préférés, playlist d'inspiration |
| **Hors des styles à éviter** et hors de ta liste **Exclues** | — |
| **Disponible à ton niveau de travail** | La difficulté doit exister dans la map |
| **Jamais jouée** d'après BeatLeader (ou pas depuis 3 semaines) | Pour la nouveauté |
| **Tempo adapté à la phase** | Lent à l'échauffement, rapide dans la montée |
| **Durée compatible** avec la séance | La somme des maps et des menus doit tomber sur ta durée cible |
| **Pas trop lourde** pour un casque autonome (option) | Les wall maps, modcharts et maps à effets lourds (Noodle Extensions, Mapping Extensions, Vivify) font ramer le Quest. Les effets de lumière simples (Chroma) restent acceptés |

Claude varie aussi les artistes d'une séance à l'autre, et privilégie les maps à la **construction fluide**, avec des enchaînements qui suivent le mouvement naturel de la main.

Pour la **map ranked**, la recherche se fait sur BeatLeader parmi les maps classées, dans une fourchette d'étoiles calée sur ta meilleure map ranked récente.

---

## Lire la playlist dans le jeu

La playlist elle-même n'affiche aucune information dans le jeu, mais **sa description, si**. Tu la trouves dans le menu des playlists BeatSaver du jeu. Exemple :

```
— Échauffement —
1. Leave Before You Love Me – Marshmello & Jonas Brothers · Hard · 0/5
2. 🎧 Lifestyles of the Rich & Famous – Good Charlotte (pop punk) · Hard
3. Your Love – David Guetta & Showtek · Hard · 0/5
— Cœur —
4. Superstar – Pegboard Nerds · Hard · 1/5
— Objectifs · 2-3 essais max puis enchaîne —
5. 🎯 Scared To Be Lonely – Martin Garrix & Dua Lipa · Expert · 1/5 (seuil 22)
— Cœur —
6. Levels – Avicii · Hard · 3/5
7. ⭐ Click Bait (ranked) – S3RL · Hard · 6,7★ · 1/5
…
— Retour au calme —
15. Born To Be Yours – Kygo & Imagine Dragons · Hard · 3/5
⏱️ ~57 min
🕒 2026-12-17T13:45:00Z
```

| Symbole | Signification |
|---|---|
| `n/5` | Nombre de séances déjà jouées avec cette map |
| 🎧 | Découverte du jour |
| 🎯 | Objectif, avec son seuil d'erreurs |
| ⚠️ | Seuil dépassé à la dernière séance |
| ⭐ | Map ranked bonus |
| ♥ | Favorite, sans compteur |
| 🕒 | Heure de la dernière mise à jour (ne pas supprimer) |

> Tu peux modifier la description à la main sur BeatSaver, par exemple pour remettre un compteur à zéro. La tâche repart toujours de la description actuelle.

![Description de la playlist dans le jeu](images/description-jeu.png)

---

## Le bilan de séance

Après chaque séance détectée, tu reçois un bilan aéré de ce type :

```
🏁 **Séance du jeudi 17 décembre**

📊 **En chiffres**
19 essais · 13 maps terminées · 6 échecs
3,3 erreurs par map en Hard (3,8 la dernière fois)

🏆 **Full combos**
• Leave Before You Love Me, dès le premier essai
• Superstar, 94,4 %

🎯 **Expert**
• Scared To Be Lonely : terminée dès le premier essai, 18 erreurs (seuil 22)

⚠️ **À retravailler**
• Sandstorm : 11 erreurs

💡 **Conseil**
Sur Sandstorm, 9 de tes 11 erreurs sont des coupes dans le mauvais sens.
Prends le temps de lire la direction de la flèche avant de couper.

🎧 **Découverte**
Butterfly – Swingrowers (electro swing)

⏱️ **Prochaine séance**
~58 min

🔄 **Sorties**
• Welcome to the Club (Expert non terminée)

🔗 https://beatsaver.com/playlists/<id>
```

Quand une map dépasse 5 erreurs, Claude peut analyser son **replay public** sur BeatLeader pour repérer un motif d'erreur récurrent : même main, même case, même enchaînement.

![Bilan de séance sur le téléphone](images/bilan-fr.png)

---

## Personnaliser

Le plus simple : repasser par le [configurateur](configurateur/index.html), qui garde tes réponses précédentes, puis remplacer le prompt de ta tâche.

| Réglage | Valeur par défaut |
|---|---|
| Niveau de travail / niveau objectif | Hard / Expert |
| Séances par map | 5 |
| Objectifs simultanés | 2 |
| Durée de séance | 60 min |
| Temps de menu par map | 40 s |
| Horaires de passage | 14 h 37 et 21 h 37 |
| Détection de séance | 6 maps en 2 h, puis 45 min de calme |
| Seuil d'erreurs | 2,5 % des notes, minimum 15 |
| Découverte, map ranked, bilan, objectifs au milieu | activés |

**Lancement manuel (« bouton »)** : lance la tâche à la main depuis la liste de tes tâches programmées. En dehors des horaires prévus, elle régénère la playlist même sans séance détectée.

---

## Limites connues

- **L'ordinateur doit être allumé**, avec Chrome ouvert et l'extension connectée, aux heures de passage. Sinon, la tâche réessaie au passage suivant.
- **Les sessions BeatLeader et BeatSaver doivent rester ouvertes** dans ce Chrome. La tâche te prévient si BeatLeader est déconnecté.
- **Les noms de difficulté des mappers ne sont pas homogènes** : certaines maps notées « Normal » se jouent comme du Hard. La tâche le signale quand elle le repère.
- **Coût** : chaque passage est une session Claude. Les passages sans séance s'arrêtent très vite, mais ils comptent quand même.

---

## Pistes d'évolution

- Utiliser les **notes de difficulté estimées par BeatLeader**, y compris sur les maps non ranked, pour choisir les nouvelles maps au bon niveau.
- Suivre les **statistiques des replays** sur la durée, par exemple la précision de chaque main.
- Une **connexion directe aux API** BeatLeader et BeatSaver, pour se passer de Chrome. Ça demanderait toutefois à chaque utilisateur d'enregistrer une application chez les deux services.
- Publier la playlist en **fichier `.bplist` synchronisé par URL**, pour se passer de la modification de playlist sur BeatSaver.

---

## Crédits

- [BeatLeader](https://beatleader.com) pour les scores, les essais et les replays.
- [BeatSaver](https://beatsaver.com) pour les maps et les playlists.
- Les mappers de la communauté, sans qui rien de tout ça n'existerait.

## Licence

[MIT](LICENSE)
