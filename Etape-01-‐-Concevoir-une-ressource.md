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