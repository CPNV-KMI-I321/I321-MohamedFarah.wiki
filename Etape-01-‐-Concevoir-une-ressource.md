# Etape 01 - Concevoir une ressource

## Modèle de données : Pizza

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| id | entier | oui (auto) | Identifiant unique |
| name | texte | oui | Nom de la pizza |
| price | décimal | oui | Prix en CHF |
| ingredients | texte | oui | Liste des ingrédients |
| isPizzaOfTheMoment | booléen | oui (false par défaut) | Pizza mise en avant |
| image | texte (URL) | non | Visuel, uniquement pour la pizza du moment |
| quantityLimit | entier | non | Quantité maximale par soir |

Exemple :
```json
{
  "id": 1,
  "name": "La Diavola",
  "price": 19.00,
  "ingredients": "Merguez, salami piquant, poivrons, oignons rouges, mozzarella fior di latte",
  "isPizzaOfTheMoment": true,
  "image": "https://exemple.ch/images/diavola.jpg",
  "quantityLimit": 10
}


## Routes de la ressource Pizzas

| Méthode | Route | Action | Succès | Erreurs |
|---|---|---|---|---|
| GET | /api/pizzas | Lister toutes les pizzas | 200 OK | - |
| GET | /api/pizzas/:id | Afficher une pizza | 200 OK | 404 Not Found |
| POST | /api/pizzas | Créer une pizza | 201 Created | 400 Bad Request |
| PUT | /api/pizzas/:id | Modifier une pizza | 200 OK | 400 Bad Request, 404 Not Found |
| DELETE | /api/pizzas/:id | Supprimer une pizza | 204 No Content | 404 Not Found |

Conventions appliquées : ressource au pluriel, noms et non verbes dans l'URL, l'action est portée par la méthode HTTP. [1]

## Sources
1. Microsoft Azure — Best practices for RESTful web API design : https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design
2. MDN — Méthodes de requête HTTP : https://developer.mozilla.org/fr/docs/Web/HTTP/Reference/Methods
3. MDN — Codes de statut HTTP : https://developer.mozilla.org/fr/docs/Web/HTTP/Reference/Status
```