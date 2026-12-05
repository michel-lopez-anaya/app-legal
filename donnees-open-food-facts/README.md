# Données nutritionnelles de Snake — base dérivée d'Open Food Facts

**Ce dossier contient un sous-ensemble d'Open Food Facts, publié sous ODbL 1.0**
pour satisfaire l'obligation de **partage à l'identique** (licence ODbL,
article 4.4 ; décision `V-012`, obligation L-3 de `A303`).

Publication : <https://michel-lopez-anaya.github.io/app-legal/donnees-open-food-facts/>

## Ce que contient ce dossier

| Fichier | Rôle |
|---|---|
| `snake-aliments-2000.json` | **les données** : 2 000 aliments, `id`, `nom`, `kcal_100g`, et `favori` pour cinq d'entre eux |
| `snake-aliments-2000.meta.json` | **d'où elles viennent** : source, date d'extraction, 83 requêtes, filtres appliqués, statistiques de sélection |
| `LICENCE-ODbL.txt` | **la licence**, qui doit accompagner les données partout où elles vont |
| `README.md` | ce fichier |

## Attribution (obligation de la licence)

Les données proviennent d'**Open Food Facts** (<https://world.openfoodfacts.org>),
base de données collaborative **publiée sous Open Database License (ODbL) v1.0**
(<https://opendatacommons.org/licenses/odbl/1-0/>).

Le sous-ensemble ci-joint est une **base dérivée** : il a été extrait du service
de recherche d'Open Food Facts le **2026-11-13**, filtré et dédupliqué par
`src/tool/generer_extrait_off.py`.

## Ce que vous pouvez en faire (ODbL)

- **Partager** : copier, distribuer, transmettre la base.
- **Créer** : produire des œuvres à partir de cette base.
- **Adapter** : modifier, transformer, construire à partir d'elle.

**À trois conditions** :

1. **Attribution** : créditer Open Food Facts et cette base dérivée, avec un lien
   vers la licence ODbL.
2. **Partage à l'identique** : si vous diffusez une version modifiée de cette
   base, **vous devez la publier sous ODbL**. C'est ce qui rend ce dossier
   nécessaire : la licence se propage, elle ne s'éteint pas.
3. **Ouverture** : si vous redistribuez la base, ne la verrouillez pas par des
   mesures techniques (DRM, restriction d'accès) qui empêcheraient les autres
   d'en faire usage.

Le texte intégral fait foi : voir `LICENCE-ODbL.txt`.

## Avertissement sur les valeurs

Les calories sont celles **déclarées par les contributeurs** d'Open Food Facts.
Elles **ne sont pas vérifiées** par le projet Snake. La base contient des erreurs
de saisie, des noms en langue étrangère et des fautes. Ce ne sont pas des données
de référence : pour une allergie ou un régime médical, fiez-vous à l'étiquette du
produit.

## Format du fichier de données

```json
[
  { "id": "off-00004011", "nom": "Bananer Bama", "kcal_100g": 89.0 },
  { "id": "off-0563420000543", "nom": "Yaourt nature", "kcal_100g": 43.0, "favori": true }
]
```

- `id` : `off-` suivi du code produit Open Food Facts ;
- `nom` : nom du produit tel que déclaré ;
- `kcal_100g` : énergie pour 100 g, en kilocalories ;
- `favori` : présent et `true` pour cinq aliments, absent sinon (démonstration).

## Empreinte

Voir `SHA256SUMS.txt` à la racine du dossier produit : elle couvre chaque
fichier publié, pour que vous puissiez vérifier que ce que vous téléchargez est
bien ce qui a été publié.
