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

### 4. Mettre à jour une pizza

Besoin métier : le pizzaïolo modifie le prix ou les ingrédients d'une pizza existante.

**Structure de l'appel**

| Critères | Valeur |
|---|---|
| Verbe HTTP | PATCH |
| Chemin | /api/pizzas/:id |
| Paramètres | id (dans le chemin, entier, obligatoire) + corps de la requête (JSON) contenant uniquement les champs à modifier |
| Type de média envoyé | application/json |

**Exemple de corps de requête** (PATCH /api/pizzas/1)
```json
{
  "price": 13.5,
  "ingredients": ["Tomate", "Mozzarella", "Basilic"]
}
```

**Structure de la réponse « Successful »**

| Critères | Valeur |
|---|---|
| Code | 200 |
| Description | Pizza mise à jour |
| Type de média | application/json |

**Exemple de réponse**
```json
{
  "id": 1,
  "title": "Margherita",
  "image": null,
  "ingredients": ["Tomate", "Mozzarella", "Basilic"],
  "price": 13.5
}
```

**Réponses d'erreur**

| Code | Cas |
|---|---|
| 400 | Données invalides (ex. prix non numérique) |
| 404 | Aucune pizza ne correspond à cet id |

### 5. Supprimer une pizza

Besoin métier : le pizzaïolo retire une pizza de sa carte.

**Structure de l'appel**

| Critères | Valeur |
|---|---|
| Verbe HTTP | DELETE |
| Chemin | /api/pizzas/:id |
| Paramètres | id (dans le chemin, entier, obligatoire) |

**Structure de la réponse « Successful »**

| Critères | Valeur |
|---|---|
| Code | 204 |
| Description | Pizza supprimée, aucun contenu renvoyé |
| Type de média | aucun |

**Réponse d'erreur**

| Code | Cas |
|---|---|
| 404 | Aucune pizza ne correspond à cet id |

## Récapitulatif

| Fonctionnalité | Verbe | Chemin | Succès | Erreurs |
|---|---|---|---|---|
| Lister les pizzas | GET | /api/pizzas | 200 | - |
| Afficher une pizza | GET | /api/pizzas/:id | 200 | 404 |
| Ajouter une pizza | POST | /api/pizzas | 201 | 400 |
| Mettre à jour une pizza | PATCH | /api/pizzas/:id | 200 | 400, 404 |
| Supprimer une pizza | DELETE | /api/pizzas/:id | 204 | 404 |

Conventions appliquées : ressource au pluriel, noms et non verbes dans l'URL, l'action est portée par la méthode HTTP. [1]

## Sources
1. Microsoft Azure — Best practices for RESTful web API design : https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design
2. MDN — Méthodes de requête HTTP : https://developer.mozilla.org/fr/docs/Web/HTTP/Reference/Methods
3. MDN — Codes de statut HTTP : https://developer.mozilla.org/fr/docs/Web/HTTP/Reference/Status
4. CPNV — I321, Définir les routes : https://cpnv-kmi-i321.github.io/I321/laboratoires/projet-foodtruck/etape-01-concevoir-une-ressource/definir-les-routes/


## Modèle de données (Merise)

### MCD — Modèle Conceptuel de Données

```mermaid
flowchart LR
    P["PIZZAS<br/>────────<br/>title : Texte (unique)<br/>image : Texte<br/>price : Nombre décimal"]
    C(("contenir"))
    I["INGREDIENTS<br/>────────<br/>name : Texte (unique)"]
    P ---|"1,N"| C
    C ---|"0,N"| I
```

- Une pizza contient au minimum 1 et au maximum N ingrédients (1,N).
- Un ingrédient est contenu dans 0 à N pizzas (0,N).
- Identifiants naturels : le titre de la pizza et le nom de l'ingrédient sont uniques.

### MLD — Modèle Logique de Données

```mermaid
erDiagram
    PIZZAS ||--o{ PIZZAS_INGREDIENTS : contient
    INGREDIENTS ||--o{ PIZZAS_INGREDIENTS : "est contenu dans"
    PIZZAS {
        INTEGER id PK
        VARCHAR title UK "100, obligatoire"
        VARCHAR image "255, facultatif"
        DECIMAL price "5,2, obligatoire"
    }
    INGREDIENTS {
        INTEGER id PK
        VARCHAR name UK "100, obligatoire"
    }
    PIZZAS_INGREDIENTS {
        INTEGER pizza_id PK, FK
        INTEGER ingredient_id PK, FK
    }
```

- L'association N à N « contenir » devient la table intermédiaire PIZZAS_INGREDIENTS.
- Sa clé primaire est composée des deux clés étrangères (pizza_id, ingredient_id).
- Contraintes d'unicité : PIZZAS.title et INGREDIENTS.name.

Source : CPNV — I321, Conception du modèle de données : https://cpnv-kmi-i321.github.io/I321/laboratoires/projet-foodtruck/etape-01-concevoir-une-ressource/conception-du-modele-de-donnees/


## Une première séquence : créer une pizza

Le diagramme de séquence PlantUML se trouve dans le dépôt : `docs/sequence-create-pizza.puml`.

Responsabilité de chaque couche :

| Couche | Fichier | Responsabilité |
|---|---|---|
| Global Router | app.js | Reçoit la requête et la délègue au routeur de la ressource |
| Pizza Router | pizzaRoutes.js | Associe le verbe HTTP et le chemin à une fonction du controller |
| Controller | pizzaController.js | Pilote le traitement et choisit le code HTTP de la réponse |
| Entity | Pizza | Valide les données et dialogue avec la base de données |
| Base de données | - | Stocke les pizzas |

### Différences avec l'exemple fourni

| Exemple fourni (produits) | Notre conception (pizzas) | Justification |
|---|---|---|
| Création réussie : 200 OK | 201 Created | Une création réussie doit renvoyer 201 [1][3] |
| Réponse : {"success":true,"message":"..."} | Réponse : la pizza créée avec son id | Le client récupère directement la ressource et son identifiant [1] |
| Chemin versionné /api/v1/products | Chemin /api/pizzas | Pas de gestion de version pour l'instant |
| Entité Sequelize + MySQL | Données en mémoire pour l'instant | La base de données sera ajoutée dans une étape ultérieure |

Sources :
- PlantUML — Diagrammes de séquence : https://plantuml.com/fr/sequence-diagram
- CPNV — I321, Une première séquence : https://cpnv-kmi-i321.github.io/I321/laboratoires/projet-foodtruck/etape-01-concevoir-une-ressource/une-premiere-sequence.html