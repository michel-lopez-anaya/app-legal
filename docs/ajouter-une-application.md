# Ajouter une application au site

Ce guide explique comment ajouter les documents légaux d'une nouvelle application. Il prend pour exemple la Calculatrice, située dans le dossier `calculatrice/`.

## 1. Créer le dossier de l'application

Le nom du dossier sert d'identifiant et fait partie de l'URL publique. Utilisez des minuscules, sans accents ni espaces, par exemple `mon-app`.

```
mon-app/
  index.html                          Page de l'application (liste des documents)
  politique-de-confidentialite.html
  conditions-utilisation.html
  mentions-legales.html
```

Copiez le dossier `calculatrice/` comme point de départ, puis adaptez le contenu.

## 2. Adapter chaque page

Dans chaque fichier HTML :

- Remplacez le titre (`<title>`) et le `<h1>` par le nom de l'application.
- Rédigez le contenu juridique propre à l'application. Les textes de la Calculatrice sont fictifs et ne doivent pas être réutilisés tels quels.
- Mettez à jour la date de « Dernière mise à jour ».
- Supprimez le bloc `avertissement` une fois le contenu réel en place.

Les chemins vers le style et la licence sont relatifs (`../assets/style.css`, `../LICENSE.md`) : ne les modifiez pas, ils fonctionnent pour tout dossier situé à la racine.

## 3. Déclarer l'application sur la page d'accueil

Ajoutez une entrée dans [apps.json](../apps.json). La page d'accueil lit ce fichier pour afficher la liste des applications.

```json
{
  "id": "mon-app",
  "nom": "Mon App",
  "description": "Courte description affichée sous le nom."
}
```

- `id` doit être exactement le nom du dossier.
- Séparez les entrées par une virgule, et veillez à ce que le fichier reste du JSON valide.

## 4. Vérifier en local

La page d'accueil charge `apps.json` avec `fetch`, ce qui ne fonctionne pas en ouvrant directement le fichier (`file://`). Lancez un petit serveur local depuis la racine du dépôt :

```bash
python3 -m http.server 8000
```

Puis ouvrez `http://localhost:8000/` et vérifiez :

- la nouvelle application apparaît dans la liste ;
- son lien mène à la page de l'application ;
- chaque document s'ouvre et les liens de retour fonctionnent.

## 5. Publier

```bash
git add mon-app apps.json
git commit -m "Ajoute les documents légaux de Mon App"
git push
```

GitHub Pages met le site à jour automatiquement. Les URLs des documents sont alors, par exemple :

```
https://<utilisateur>.github.io/<depot>/mon-app/politique-de-confidentialite.html
```

Ces URLs sont celles à renseigner dans la Google Play Console.

## Points d'attention

- **Ne changez plus le nom du dossier** une fois l'URL donnée à Google Play : elle ne fonctionnerait plus.
- Supprimez l'application d'exemple `calculatrice/` et son entrée dans `apps.json` avant la mise en ligne définitive, si vous ne voulez pas l'afficher publiquement.
