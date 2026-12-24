# Salat — Horaires de prière

Application web installable (PWA) en français pour consulter les horaires de
prière, suivre la prochaine prière et trouver la direction de la Qibla.
Elle fonctionne hors ligne après un premier chargement.

## Fonctionnalités

- Horaires de Fajr, Dhuhr, Asr, Maghrib et Isha, plus le lever du soleil
- Prochaine prière avec compte à rebours, y compris Fajr du lendemain
- Date hégirienne
- Géolocalisation ou recherche de ville
- Plusieurs méthodes de calcul, dont l'UOIF pour la France
- Boussole de Qibla
- Adhan automatique : carillon intégré ou fichier audio personnalisé
- Le fichier audio personnalisé est conservé sur l'appareil grâce à IndexedDB
- Horaires pré-téléchargés par mois et disponibles hors ligne
- Installation sur l'écran d'accueil, sur iOS comme sur Android

## Utilisation

Ouvrez l'application dans le navigateur, autorisez la géolocalisation ou
cherchez votre ville dans les réglages, puis choisissez la méthode de calcul
adaptée à votre mosquée.

Sur iPhone, utilisez **Partager → Sur l'écran d'accueil** pour installer
l'application. Sur Android, utilisez le bouton **Installer** lorsqu'il est
proposé, ou le menu du navigateur.

## Limites importantes

- L'adhan et les notifications se déclenchent lorsque l'application est
  ouverte ou vient d'être utilisée. Une PWA sans serveur de notifications
  push ne peut pas garantir un réveil lorsque le téléphone a fermé
  l'application depuis longtemps.
- Les horaires dépendent de la méthode de calcul choisie. En cas de doute,
  référez-vous à la mosquée la plus proche.

## Données et sources

- Horaires et Qibla : [API Aladhan](https://aladhan.com/prayer-times-api)
- Recherche de ville : [OpenStreetMap / Nominatim](https://nominatim.openstreetmap.org/)
- Réglages, horaires en cache et adhan personnalisé : stockés localement
  dans le navigateur, sur l'appareil de l'utilisateur

## Développement local

Aucune étape de compilation n'est nécessaire. Servez simplement le dossier
avec un serveur HTTP local, par exemple :

```bash
python3 -m http.server 8000
```

Puis ouvrez `http://localhost:8000`.

## Structure

- `index.html` — interface et logique de l'application
- `manifest.json` — configuration de la PWA
- `sw.js` — service worker pour le fonctionnement hors ligne
- `icon.svg` — icône principale
- `icon-maskable.svg` — icône pleine page pour les lanceurs Android
- `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — icônes PNG pour iPhone et Android
- `scripts/generate-icons.py` — régénère les icônes PNG (requiert Pillow)
