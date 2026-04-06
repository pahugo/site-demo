# Contexte du site – elec-martin1

## Type de business
Électricien artisan / PME familiale (6 électriciens). Secteur : travaux électriques BTP, particuliers et professionnels. Zone géographique : Strasbourg et Alsace (67).

## Identité
- **Entreprise** : Martin Électricité
- **Fondateur** : Thomas Martin (2008)
- **Certification** : RGE Qualifelec
- **SIRET** : 512 345 678 00019
- **Couleur principale** : #f59e0b (ambre/jaune électricité)
- **Couleur sombre** : #1a1a2e (bleu nuit)

## Fichiers de données
- `config.json` : coordonnées, horaires, URLs, couleurs, métadonnées entreprise
- `content.json` : tous les textes éditoriaux (titres, descriptions, listes, boutons)

## Variables clés disponibles
### config.json
- `nom`, `slogan`, `telephone`, `telephone_href`, `email`
- `adresse_ligne1`, `adresse_ville`, `adresse_complete`
- `google_maps_url`, `instagram_url`, `facebook_url`
- `siret`, `horaires`, `zone_intervention`
- `couleur_principale`, `couleur_sombre`

### content.json
- `nav.liens[]` (label, href), `nav.cta`
- `hero.titre`, `hero.sous_titre`, `hero.cta_principal`, `hero.cta_secondaire`
- `services.titre`, `services.sous_titre`, `services.items[]` (titre, description, icone)
- `realisations.titre`, `realisations.sous_titre`, `realisations.items[]` (label, categorie)
- `apropos.titre`, `apropos.texte`, `apropos.certification`, `apropos.experience`, `apropos.clients`
- `contact.titre`, `contact.sous_titre`, `contact.form_nom`, `contact.form_email`, `contact.form_cta`
- `footer.copyright`

## Structure des fichiers Astro
- `src/layouts/Base.astro` : layout HTML global (head, meta, fonts, CSS)
- `src/pages/index.astro` : page unique (one-page) avec sections : hero, services, realisations, apropos, contact

## Règles de modification
- ✅ Modifier les valeurs dans `config.json` et `content.json` pour changer textes et coordonnées
- ✅ Ajouter/supprimer des items dans les arrays (services.items, realisations.items, nav.liens)
- ✅ Modifier les couleurs via `couleur_principale` et `couleur_sombre` dans config.json
- ❌ Ne pas modifier la structure des fichiers .astro sans régénérer le build
- ❌ Ne pas supprimer les clés obligatoires de config.json (nom, telephone, email)
- ❌ Ne pas changer le format de `telephone_href` (doit rester au format `tel:+33XXXXXXXXX`)
- ⚠️ Les icones des services sont des emojis Unicode, ils peuvent être remplacés par d'autres emojis
- ⚠️ Le site est une single-page application (une seule page index.astro), les ancres (#services, etc.) servent de navigation interne