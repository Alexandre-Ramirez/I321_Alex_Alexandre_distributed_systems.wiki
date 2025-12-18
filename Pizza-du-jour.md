# Description générale

Le module pizzaOfTheMoment gère les pizzas du jour dans l’application.
Il permet de :

* Récupérer la liste des pizzas du moment
* Récupérer une pizza du moment spécifique par ID
* Ajouter une nouvelle pizza du moment
* Modifier une pizza existante (complète ou partielle)

La table pizza_of_the_moment possède les colonnes suivantes :

Champ | Type | Description
-- | -- | --
id | INTEGER | Identifiant unique auto-incrémenté
name | VARCHAR | Nom de la pizza
description | TEXT | Description détaillée
quantity | INTEGER | Stock disponible
imageUrl | VARCHAR | Lien vers l’image
price | FLOAT | Prix de la pizza
start_date | DATE | Date de début de validité
end_date | DATE | Date de fin de validité

---
# Routes API
**Base** : /pizza-du-jour

---
### GET `/`

**Description** : Récupère toutes les pizzas du moment, avec option `limit`.
**Query Params** :

|Param|Type|Description|
|---|---|---|
|limit|Number|Nombre maximum de pizzas à retourner (optionnel)|

**Exemple** :

`GET /pizza-du-jour?limit=5

**Réponse:**


	[
	    {
	        "id": 1,
	        "name": "Pizza d’Halloween",
	        "description": "Crème, poulet, potiron, mozzarella",
	        "quantity": null,
	        "imageUrl": null,
	        "price": 17.9,
	        "start_date": "2025-10-01",
	        "end_date": "2025-10-31"
	    }
	]


---
### GET `/:id`

**Description** : Récupère une pizza du moment par son identifiant.

**Params** :

|Param|Type|Description|
|---|---|---|
|id|Number|ID de la pizza|

**Exemple** :

`GET /pizza-du-jour/1`

**Réponse** :

	[
	    {
	        "id": 1,
	        "name": "Pizza d’Halloween",
	        "description": "Crème, poulet, potiron, mozzarella",
	        "quantity": null,
	        "imageUrl": null,
	        "price": 17.9,
	        "start_date": "2025-10-01",
	        "end_date": "2025-10-31"
	    }
	]

**Codes de réponse** :

- `200 OK` : pizza trouvée
- `400 Bad Request` : ID invalide
- `404 Not Found` : pizza introuvable

---
### POST `/`

**Description** : Ajoute une nouvelle pizza du moment.

**Body (JSON)** :

	[
		{
		        "name": "Pizza Quattro Formaggi",
		        "description": "Une pizza gourmande avec mozzarella et gorgonzola",
		        "quantity": 10,
		        "imageUrl": null,
		        "price": 12.5,
		        "start_date": "2025-12-18",
		        "end_date": "2025-12-25"
		}
	]

**Réponse** :

{
  "message": "pizza_of_the_moment created",
  "id": 5
}

**Codes de réponse** :
- `201 Created` : pizza créée
- `400 Bad Request` : champs manquants ou invalides

---
### PATCH `/:id`

**Description** : Met à jour **partiellement** une pizza.  
Seul le(s) champ(s) fourni(s) sera/seront modifié(s).
**Body (JSON)** exemple :

{
"name": "Pizza d'Halloweens"
}

**Réponse** :

{
  "message": "pizza_of_the_moment updated"
}

**Codes de réponse** :
- `200 OK` : mise à jour réussie
- `400 Bad Request` : ID ou champs invalides
- `404 Not Found` : pizza introuvable

---
## Fonctions du modèle (`pizza_of_the_moment.model.js`)

|Fonction|Description|
|---|---|
|`getAllPizzaOfTheMoments(limit)`|Retourne toutes les pizzas du moment.|
|`getPizzasOfTheMomentById(id)`|Retourne la pizza correspondant à l’ID.|
|`createPizzasOfTheMoment(data)`|Crée une pizza du moment avec les champs fournis.|
|`updatePizzasOfTheMoment(id, data)`|Met à jour une pizza existante avec les données fournies (PUT complet).|

---
