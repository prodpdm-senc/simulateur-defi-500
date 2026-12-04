# Simulateur Défi 500 km · Plus de Millage

https://simulateur.plusdemillage.com

Simulateur d'autonomie pour le trajet du Défi 500 km de Plus de Millage :
rue Léger (LaSalle) → A-20 Est, sortie 314 (Lévis) → retour, à 110 km/h sur l'autoroute (509 km).

- Véhicules et cotes : RNCan (Données ouvertes et outil de recherche 2027), coefficients Road Load de l'EPA.
- Météo : Open-Meteo, en direct (vent, température, pression, humidité, précipitations à l'heure de passage).
- Bornes : base RNCan/AFDC, OpenStreetMap et ajouts vérifiés (Recharge Sprint), mises à jour chaque semaine par GitHub Actions.
- Carte : © contributeurs d'OpenStreetMap.

Site statique (HTML/JS, aucune compilation).

## Version anglaise

`/en/` : même application, interface traduite à l'affichage par `i18n.js` (tables de traduction exactes et expressions régulières).
`scripts/build_en.py` génère `en/index.html` à partir de `index.html` (balise `<base href="/">`, `lang="en-CA"`, métadonnées et liens traduits).
Après toute modification de `index.html`, relancer `python3 scripts/build_en.py`. Tout nouveau texte affiché doit aussi être ajouté dans `i18n.js`.
