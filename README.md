# Wait Until 100

Jeu Roblox de progression linéaire : avance de **0 à 100** en attendant, zone après zone.

## Concept

- Le joueur progresse de 0 à 100 le long d'un chemin qui se révèle au fur et à mesure.
- La map est découpée en zones thématiques, avec des repères reconnaissables et un éclairage travaillé pour l'ambiance.
- Des skips payants permettent d'avancer plus vite.
- Terminer l'expérience sans utiliser de skip donne des récompenses.
- La caméra est limitée pour garder la découverte progressive et cacher les zones pas encore terminées.

## Fonctionnalités

- Système d'événements dynamiques par joueur : tempête (pluie, teinte, éclairs), blackout, speed boost.
- Leaderboard.
- Décorations de zones : pylônes lumineux, lanternes, fleurs, flèches de guidage.
- Effets visuels côté client et gestion des modificateurs de vitesse côté serveur.

## Stack technique

- [Roblox Studio](https://create.roblox.com/) pour la map et les tests.
- [roblox-ts](https://roblox-ts.com/) : le code est écrit en TypeScript et compilé en Luau.
- [Rojo](https://rojo.space/) pour synchroniser le code avec Studio (`default.project.json`).
- ESLint et Prettier pour la qualité du code.

## Structure du projet

```
src/
  client/   Code côté client (effets visuels, interface)
  server/   Code côté serveur (services, événements, progression)
  shared/   Code partagé entre client et serveur (config, types)
```

## Démarrage

Prérequis : Node.js, Roblox Studio et le plugin Rojo.

```bash
npm install
npm run watch
```

Puis, dans un autre terminal, lance Rojo pour synchroniser avec Studio :

```bash
rojo serve
```

Pour compiler une seule fois :

```bash
npm run build
```

## État du projet

Projet en développement actif. La map validée est conservée et améliorée par petites touches plutôt que régénérée.
