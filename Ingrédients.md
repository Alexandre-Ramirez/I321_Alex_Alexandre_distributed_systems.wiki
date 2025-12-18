# Module `ingredients`

## Description générale

Le module **ingredients** gère les ingrédients disponibles dans l’application.  
Il permet de :

- Récupérer la liste des ingrédients
- Récupérer un ingrédient spécifique par ID
- Ajouter un nouvel ingrédient
- Modifier un ingrédient existant
- Supprimer un ingrédient
- (Optionnel) Récupérer les ingrédients liés à une pizza

---

## Structure de la table `ingredients`

| Champ | Type | Description |
|------|------|------------|
| id | INTEGER | Identifiant unique auto-incrémenté |
| name | VARCHAR | Nom de l’ingrédient |
| gramme | INTEGER | Quantité en grammes |
| country | VARCHAR | Pays d’origine |

---

## Routes API

**Base :** `/ingredients`

---

### GET `/`

#### Description  
Récupère tous les ingrédients disponibles.

#### Query Params

| Param | Type | Description |
|------|------|------------|
| limit | Number | Nombre maximum d’ingrédients retournés (optionnel) |

#### Exemple
```http
GET /ingredients?limit=5
```

#### Réponse
```json
[
  {
    "id": 1,
    "name": "Mozzarella",
    "gramme": 125,
    "country": "Italie"
  }
]
```

#### Codes de réponse

- **200 OK** : ingrédients récupérés
- **400 Bad Request** : paramètre `limit` invalide
- **404 Not Found** : aucun ingrédient trouvé

---

### GET `/:id`

#### Description  
Récupère un ingrédient par son identifiant.

#### Params

| Param | Type | Description |
|------|------|------------|
| id | Number | ID de l’ingrédient |

#### Exemple
```http
GET /ingredients/1
```

#### Réponse
```json
{
  "id": 1,
  "name": "Mozzarella",
  "gramme": 125,
  "country": "Italie"
}
```

#### Codes de réponse

- **200 OK** : ingrédient trouvé
- **400 Bad Request** : ID invalide
- **404 Not Found** : ingrédient introuvable

---

### POST `/`

#### Description  
Ajoute un nouvel ingrédient.

#### Body (JSON)
```json
{
  "name": "Basilic",
  "gramme": 5,
  "country": "Suisse"
}
```

#### Réponse
```json
{
  "id": 5,
  "name": "Basilic",
  "gramme": 5,
  "country": "Suisse"
}
```

#### Codes de réponse

- **201 Created** : ingrédient créé
- **400 Bad Request** : données invalides

---

### PUT `/:id`

#### Description  
Met à jour un ingrédient existant.  
Tous les champs sont requis.

#### Params

| Param | Type | Description |
|------|------|------------|
| id | Number | ID de l’ingrédient |

#### Body (JSON)
```json
{
  "name": "Mozzarella di Bufala",
  "gramme": 150,
  "country": "Italie"
}
```

#### Réponse
```json
{
  "id": 1,
  "name": "Mozzarella di Bufala",
  "gramme": 150,
  "country": "Italie"
}
```

#### Codes de réponse

- **200 OK** : ingrédient mis à jour
- **400 Bad Request** : données invalides
- **404 Not Found** : ingrédient introuvable

---

### DELETE `/:id`

#### Description  
Supprime un ingrédient par son identifiant.

#### Params

| Param | Type | Description |
|------|------|------------|
| id | Number | ID de l’ingrédient |

#### Réponse
```json
{
  "message": "Ingredient with id 1 deleted successfully"
}
```

#### Codes de réponse

- **200 OK** : ingrédient supprimé
- **400 Bad Request** : ID invalide
- **404 Not Found** : ingrédient introuvable

---

### GET `/:id/ingredients` *(optionnel)*

#### Description  
Récupère les ingrédients liés à une pizza.  
Cette route délègue le traitement au module `pizzas`.

#### Exemple
```http
GET /ingredients/1/ingredients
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

## Fonctions du modèle (`ingredient.model.js`)

| Fonction | Description |
|--------|------------|
| `getAllIngredients(limit)` | Retourne tous les ingrédients avec limite optionnelle |
| `getIngredientById(id)` | Retourne un ingrédient par ID |
| `postIngredient(name, gramme, country)` | Crée un nouvel ingrédient |

---

## Fonctions du contrôleur (`ingredientController.js`)

| Fonction | Description |
|--------|------------|
| `getAllIngredients(req, res)` | Liste tous les ingrédients |
| `getIngredientById(req, res)` | Récupère un ingrédient par ID |
| `postIngredient(req, res)` | Crée un ingrédient |
| `updateIngredient(req, res)` | Met à jour un ingrédient |
| `deleteIngredient(req, res)` | Supprime un ingrédient |
