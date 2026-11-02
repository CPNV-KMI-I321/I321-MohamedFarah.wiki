# Etape 01 - Concevoir une ressource

## Modèle de données : Pizza

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| id | entier | oui (auto) | Identifiant unique, attribué par le serveur |
| title | texte | oui | Nom de la pizza |
| image | texte (URL) ou null | non | Visuel, uniquement pour la pizza du moment |
| ingredients | tableau de textes | oui | Liste des ingrédients |
| price | décimal | oui | Prix en CHF |

La gestion de la « pizza du moment » n'est pas traitée à cette étape.

Exemple :
```json
{
  "id": 1,
  "title": "Margherita",
  "image": null,
  "ingredients": ["Tomate", "Mozzarella"],
  "price": 12.0
}
```

## Routes de la ressource Pizzas

### 1. Lister les pizzas

Besoin métier : afficher toutes les pizzas actuellement proposées sur la carte.

**Structure de l'appel**

| Critères | Valeur |
|---|---|
| Verbe HTTP | GET |
| Chemin | /api/pizzas |
| Paramètres | Aucun |

**Structure de la réponse « Successful »**

| Critères | Valeur |
|---|---|
| Code | 200 |
| Description | Liste des pizzas |
| Type de média | application/json |

**Exemple de réponse**
```json
[
  {
    "id": 1,
    "title": "Margherita",
    "image": null,
    "ingredients": ["Tomate", "Mozzarella"],
    "price": 12.0
  },
  {
    "id": 2,
    "title": "La Diavola",
    "image": "https://exemple.ch/images/diavola.jpg",
    "ingredients": ["Merguez", "Salami piquant", "Poivrons", "Oignons rouges", "Mozzarella fior di latte"],
    "price": 19.0
  }
]
```

### 2. Afficher une pizza

Besoin métier : consulter le détail d'une pizza précise de la carte.

**Structure de l'appel**

| Critères | Valeur |
|---|---|
| Verbe HTTP | GET |
| Chemin | /api/pizzas/:id |
| Paramètres | id (dans le chemin, entier, obligatoire) |

**Structure de la réponse « Successful »**

| Critères | Valeur |
|---|---|
| Code | 200 |
| Description | La pizza demandée |
| Type de média | application/json |

**Exemple de réponse** (GET /api/pizzas/1)
```json
{
  "id": 1,
  "title": "Margherita",
  "image": null,
  "ingredients": ["Tomate", "Mozzarella"],
  "price": 12.0
}
```

**Réponse d'erreur**

| Code | Cas |
|---|---|
| 404 | Aucune pizza ne correspond à cet id |

### 3. Ajouter une pizza

Besoin métier : le pizzaïolo ajoute une nouvelle pizza à sa carte.

**Structure de l'appel**

| Critères | Valeur |
|---|---|
| Verbe HTTP | POST |
| Chemin | /api/pizzas |
| Paramètres | Corps de la requête (JSON) : title, image, ingredients, price |
| Type de média envoyé | application/json |

**Exemple de corps de requête**
```json
{
  "title": "4 Saisons",
  "image": null,
  "ingredients": ["Jambon", "Champignons frais", "Poivrons", "Artichauts", "Mozzarella"],
  "price": 17.0
}
```

**Structure de la réponse « Successful »**

| Critères | Valeur |
|---|---|
| Code | 201 |
| Description | Pizza créée |
| Type de média | application/json |

**Exemple de réponse**
```json
{
  "id": 3,
  "title": "4 Saisons",
  "image": null,
  "ingredients": ["Jambon", "Champignons frais", "Poivrons", "Artichauts", "Mozzarella"],
  "price": 17.0
}
```

**Réponse d'erreur**

| Code | Cas |
|---|---|
| 400 | Données invalides ou champ obligatoire manquant (title, ingredients, price) |