# Module `pizzas`

## Description générale

Le module **pizzas** gère les pizzas standards disponibles dans l’application.  
Il permet de :

- Récupérer la liste des pizzas
- Récupérer une pizza spécifique par ID
- Récupérer les ingrédients d’une pizza
- Ajouter une nouvelle pizza
- Modifier le prix d’une pizza
- Supprimer une pizza

---

## Structure de la table `pizzas`

| Champ | Type | Description |
|------|------|------------|
| id | INTEGER | Identifiant unique auto-incrémenté |
| name | VARCHAR | Nom de la pizza |
| description | TEXT | Description détaillée |
| imageUrl | VARCHAR | Lien vers l’image (optionnel) |
| price | FLOAT | Prix de la pizza |

---

## Routes API

**Base :** `/pizzas`

---

### GET `/`

#### Description  
Récupère toutes les pizzas disponibles.

#### Query Params

| Param | Type | Description |
|------|------|------------|
| limit | Number | Nombre maximum de pizzas retournées (optionnel) |

#### Exemple
```http
GET /pizzas?limit=3
```

#### Réponse
```json
[
  {
    "id": 1,
    "name": "Margherita",
    "description": "Sauce tomate, mozzarella, basilic",
    "imageUrl": null,
    "price": 10.5
  }
]
```

#### Codes de réponse

- **200 OK** : pizzas récupérées
- **400 Bad Request** : paramètre `limit` invalide
- **404 Not Found** : aucune pizza trouvée

---

### GET `/:id`

#### Description  
Récupère une pizza par son identifiant.

#### Params

| Param | Type | Description |
|------|------|------------|
| id | Number | ID de la pizza |

#### Exemple
```http
GET /pizzas/1
```

#### Réponse
```json
{
  "id": 1,
  "name": "Margherita",
  "description": "Sauce tomate, mozzarella, basilic",
  "imageUrl": null,
  "price": 10.5
}
```

#### Codes de réponse

- **200 OK** : pizza trouvée
- **400 Bad Request** : ID invalide
- **404 Not Found** : pizza introuvable

---

### GET `/:id/ingredients`

#### Description  
Récupère la liste des ingrédients associés à une pizza.

#### Params

| Param | Type | Description |
|------|------|------------|
| id | Number | ID de la pizza |

#### Exemple
```http
GET /pizzas/1/ingredients
```

#### Réponse
```json
{
  "pizzaId": 1,
  "ingredients": [
    { "id": 2, "name": "Mozzarella" },
    { "id": 5, "name": "Basilic" }
  ]
}
```

---

### POST `/`

#### Description  
Ajoute une nouvelle pizza.

#### Body (JSON)
```json
{
  "name": "Pizza Reine",
  "description": "Tomate, mozzarella, jambon, champignons",
  "price": 13.5,
  "imageUrl": null
}
```

---

### PATCH `/:id/price`

#### Description  
Met à jour uniquement le prix d’une pizza existante.

#### Body (JSON)
```json
{
  "price": 14.9
}
```

---

### DELETE `/:id`

#### Description  
Supprime une pizza par son identifiant.

---

## Fonctions du modèle (`pizza.model.js`)

| Fonction | Description |
|--------|------------|
| `getAllPizzas(limit)` | Retourne toutes les pizzas avec limite optionnelle |
| `getPizzaById(id)` | Retourne une pizza par son ID |
| `getPizzaIngredients(pizzaId)` | Retourne les ingrédients associés à une pizza |
| `postPizza(name, description, price, imageUrl)` | Crée une nouvelle pizza |
| `updatePizzaPrice(id, price)` | Met à jour le prix d’une pizza |
