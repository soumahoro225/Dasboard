# GeoSaaS — Dashboard géospatial adaptatif

> Application 100% statique — fonctionne directement sur GitHub Pages, sans serveur.

## Démo live

👉 `https://<votre-username>.github.io/<votre-repo>/`

## Déploiement (5 minutes)

### 1. Créer le repo GitHub

```bash
git init
git add index.html README.md
git commit -m "init: geosaas dashboard"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

### 2. Activer GitHub Pages

`Settings` → `Pages` → Source : **Deploy from a branch** → Branch : `main` → `/` (root) → **Save**

Votre app est live en ~30 secondes à l'URL :
```
https://<username>.github.io/<repo>/
```

## Fonctionnement

Tout tourne dans le navigateur — aucun serveur, aucune dépendance backend.

| Étape | Ce qui se passe |
|-------|----------------|
| Import fichier | `FileReader` lit le fichier localement |
| Profiling | Moteur de règles JS analyse les champs |
| Dashboard | Widgets générés selon le profil détecté |

## Règles de détection des widgets

| Condition | Widget |
|-----------|--------|
| Toujours | Carte MapLibre + KPIs |
| Points > 60 | Heatmap de densité |
| Champ numérique | Histogramme + stats |
| Champ catégoriel ≤ 20 valeurs | Barres horizontales |
| Champ année (1800–2100) | Timeline |
| ≥ 2 champs numériques | Scatter plot |
| Toujours en dernier | Tableau aperçu |

## Formats supportés

- **GeoJSON** (`.geojson`, `.json`) — FeatureCollection, Feature, ou Geometry
- **CSV** (`.csv`) — doit contenir des colonnes `lat` / `lon` (ou `latitude` / `longitude`)

## Stack

- MapLibre GL JS — rendu cartographique
- Chart.js — graphiques
- PapaParse — parsing CSV
- Zéro framework, zéro build tool
