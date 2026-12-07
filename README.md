# Robotex (GameProject_SDL)

**Robotex** — *a game where you can escape reality*

Jeu vidéo 2D d'action/plateforme développé en **langage C** avec la bibliothèque **SDL 1.2** (`SDL`, `SDL_image`, `SDL_ttf`, `SDL_mixer`). Projet réalisé par l'équipe **Warriors** en 1ʳᵉ année préparatoire Ingénierie Math-Info (2023).

## Équipe Warriors

- Moatez Mathlouthi 
- Majd Ayedi
- Anas Said
- Rima Ardhaoui
- Youssef Chirchi

## Thème : "City of the Future"

Le jeu se déroule dans une ville futuriste (Tatawin City) où la technologie — véhicules volants, mégaponts, robots, intelligence artificielle et internet des objets — a transformé la vie quotidienne. L'esthétique et les niveaux s'inspirent de cette vision d'une métropole dystopique du futur, façonnée par le big data et l'IA.

## Histoire

En 2060, l'ingénieur **Majd** et son collègue **Moatez** construisent des centaines de robots polyvalents destinés à l'industrie. Mais Moatez a secrètement installé un programme malveillant pour prendre le contrôle des robots et asservir l'humanité. Lorsque Majd découvre la trahison, il doit, avec l'aide de son équipe, démanteler le programme de Moatez, reprendre le contrôle des robots et sauver le monde avant qu'il ne soit trop tard.

## Personnages

| Personnage | Rôle |
|---|---|
| **Majd** | Personnage principal (joueur 1) — ingénieur, courageux et déterminé à déjouer le plan de Moatez |
| **Youssef** | Joueur 2 / allié de Majd |
| **Moatez** | Antagoniste — ancien collègue de Majd devenu ennemi, contrôle les robots |

## Niveaux

1. **Tatawin City** — la métropole futuriste où tout commence
2. **Sky Trip** — un niveau aérien
3. **Laboratory** — le laboratoire où se termine l'affrontement avec Moatez

## Fonctionnalités

- **Déplacement du personnage** : marche, saut, accroupissement, gestion de la vitesse et de l'accélération
- **Ennemis** : robots animés avec logique de déplacement / IA simple (`moveIA`), détection de collisions (AABB)
- **Niveaux multiples** (Tatawin City, Sky Trip, Laboratory) avec défilement de décor (scrolling gauche/droite)
- **Mini-carte** (minimap) suivant la position du joueur
- **Score et chronomètre** affichés à l'écran
- **Sauvegarde / chargement de partie** (fichier `savegame`)
- **Énigmes / riddles** à choix multiples intégrées comme mécanique de jeu, sur le thème de la ville du futur
- **Menu principal** : jouer, options, quitter, avec boutons animés (survol/clic)
- **Options** : bascule plein écran / fenêtré, activation/désactivation du son
- **Audio** : musiques de fond et effets sonores (`SDL_mixer`)
- **Écrans de victoire / défaite**

## Technologies et outils

- **Langage C**
- **SDL 1.2** : `SDL.h`, `SDL_image.h`, `SDL_ttf.h`, `SDL_mixer.h`
- Compilation via **Makefile** (`gcc` + `-lSDL -lSDL_ttf -lSDL_image -lSDL_mixer`)
- Création graphique : Adobe Photoshop, Adobe Illustrator, Vn (montage vidéo), Freepik (ressources graphiques)

## Structure du projet

| Fichier | Rôle |
|---|---|
| `main.c` | Boucle de jeu principale, gestion des écrans (menu, options, niveaux, énigmes, victoire/défaite) et des événements clavier/souris |
| `fonction.c` | Implémentation des fonctions du jeu (personnage, ennemis, minimap, affichage, audio, sauvegarde...) |
| `header.h` | Déclarations des structures (`personnage`, `es` pour ennemi, `minimap`, `Temps`, `enigme`...) et prototypes des fonctions |
| `Makefile` | Règles de compilation du projet |
| `file.txt` | Banque de questions des énigmes |
| `savegame` | Fichier de sauvegarde de partie |
| `*.png`, `*.jpg`, `*.bmp` | Sprites, arrière-plans, logo, boutons et éléments d'interface |
| `*.ttf` | Polices utilisées pour les textes à l'écran |
| `*.mp3`, `*.wav` | Musiques et effets sonores |

## Prérequis

- GCC (ou tout compilateur C compatible)
- SDL 1.2 et ses extensions : `libsdl1.2-dev`, `libsdl-image1.2-dev`, `libsdl-ttf2.0-dev`, `libsdl-mixer1.2-dev`

Sur une distribution Linux basée sur Debian/Ubuntu :
```bash
sudo apt-get install libsdl1.2-dev libsdl-image1.2-dev libsdl-ttf2.0-dev libsdl-mixer1.2-dev
```

## Compilation et exécution

```bash
git clone https://github.com/MMoatez/GameProject_SDL.git
cd GameProject_SDL
make
./prog
```

## Licence

Projet académique réalisé dans le cadre d'un cursus d'ingénierie (2023). Aucune licence spécifique n'est attribuée à ce jour.
