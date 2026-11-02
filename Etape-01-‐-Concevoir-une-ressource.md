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
```