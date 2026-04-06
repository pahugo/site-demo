# Martin Électricité

Site vitrine d'une entreprise d'électricité artisanale à Strasbourg.

## Fichiers de données

- `config.json` : coordonnées, URLs, couleurs, informations légales
- `content.json` : tous les textes éditoriaux du site (nav, hero, services, réalisations, à propos, contact, footer)
- `structure.json` : arborescence pages/sections pour l'interface d'édition

## Structure du site

Une seule page `index.astro` avec les sections :
1. **Nav** : liens de navigation + CTA
2. **Hero** : accroche principale + téléphone
3. **Services** : grille de 6 prestations
4. **Réalisations** : liste de références clients
5. **À propos** : présentation entreprise + stats
6. **Contact** : infos de contact + formulaire
7. **Footer** : copyright + réseaux sociaux

## Règles de modification

- Textes éditoriaux : librement modifiables via `content.json`
- Config (téléphone, email, adresse) : modifiable via `config.json`
- CSS et couleurs : modification non autorisée sans validation agence
- Structure HTML / nouvelles sections : modification non autorisée sans validation agence
- Les listes (`services.items`, `realisations.items`, `nav.liens`) acceptent l'ajout et la suppression d'éléments
