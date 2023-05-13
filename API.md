# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

## Principes de nommage

Nous utilisons des noms qui représentent les ressources manipulées ainsi que des URL significatives qui représentent l'organisation logique de nos ressources.

Les codes http appropriés sont utilisés pour indiquer le résultat d'une information, par exemple 200 Ok si une opération est réussie.

## Technologie utilisée

Nous utilisons swagger-autogen pour la génération de la documentation et swagger-ui pour afficher l'API dans le browser. 
Swagger est un ensemble d'outils qui facilite la conception et la documentation d'API.

## Ressources exposées

## shoes

La ressource shoes représente les chaussures disponibles sur le site web WeThePast.
Elle permet aux utilisateurs de d'accéder à différents détails des chaussures et des les trier selon des paramètres précis.

### GET seed

curl -X 'GET' \
  'http://localhost:5000/api/shoes/seed' \
  -H 'accept: application/json

Seed is already done!

### GET search/{searchTerm} avec nike comme paramètre
curl -X 'GET' \
  'http://localhost:5000/api/shoes/search/nike' \
  -H 'accept: application/json'

"_id": "6449479f9bd69b277e232c46",
    "name": "Nike Air Jordan 4 Retro Green",
    "price": 400,
    "tags": [
      "street",
      "Haute",
      "Jordan",
      "Nike",
      "white"

### GET tags

curl -X 'GET' \
  'http://localhost:5000/api/shoes/tags' \
  -H 'accept: application/json'

"name": "All",
    "count": 7

### GET tag/{tagName}

curl -X 'GET' \
  'http://localhost:5000/api/shoes/tag/jordan' \
  -H 'accept: application/json'

### GET {shoesId} avec 6449479f9bd69b277e232c46 comme paramètre

curl -X 'GET' \
  'http://localhost:5000/api/shoes/6449479f9bd69b277e232c46' \
  -H 'accept: application/json'

{
  "_id": "6449479f9bd69b277e232c46",
  "name": "Nike Air Jordan 4 Retro Green",
  "price": 400,
  "tags": [
    "street",
    "Haute",
    "Jordan",
    "Nike",
    "white"
  ],
  "favorite": true,
  "stars": 3,
  "imageUrl": "assets/shoes-1.jpg",
  "brand": "Nike Air Jordan",
  "size": 44,
  "createdAt": "2023-04-26T15:47:43.508Z",
  "updatedAt": "2023-04-26T15:47:43.508Z",
  "__v": 0,
  "id": "6449479f9bd69b277e232c46"
}

## users

La ressource users représente les utilisateurs du site web. 
On peut créer un nouvel utilisateur, obtenir des informations sur un utilisateur donné ou mettre à jour ces informations tel que son mail ou son mot de passe.

### GET seed

curl -X 'GET' \
  'http://localhost:5000/api/users/seed' \
  -H 'accept: application/json'

Seed is already done!

### POST login

curl -X 'POST' \
  'http://localhost:5000/api/users/login' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "email": "any",
  "password": "any"
}'

Email not found

### POST register

curl -X 'POST' \
  'http://localhost:5000/api/users/register' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "name": "any",
  "email": "any",
  "password": "any",
  "address": "any"
}'

{
  "id": "645fb1576ab2a45893df23ed",
  "email": "any",
  "name": "any",
  "address": "any",
  "isAdmin": false,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY0NWZiMTU3NmFiMmE0NTg5M2RmMjNlZCIsImVtYWlsIjoiYW55IiwiaXNBZG1pbiI6ZmFsc2UsImlhdCI6MTY4Mzk5MjkxOSwiZXhwIjoxNjg2NTg0OTE5fQ.BY3lKYVNnYgpZ2HvOGTLZ_Hl9ZBeblT4KmYk8ELqD0o"
}

## orders

La ressource orders représente les commandes effectuées par les utilisateurs sur le site web.
Elle permet de créer un nouvelle commande, de mettre à jour les informations de commandes déjà passées et de suivre l'avancement des commandes en cours.

### POST create

curl -X 'POST' \
  'http://localhost:5000/api/orders/create' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "items": "any"
}'

Error: Unauthorized

### GET newOrderForCurrentUser il faut un acces-token pour pouvoir effectuer cette requête

curl -X 'GET' \
  'http://localhost:5000/api/orders/newOrderForCurrentUser' \
  -H 'accept: application/json'

### POST pay

curl -X 'POST' \
  'http://localhost:5000/api/orders/pay' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "paymentId": "any"
}'

Error: Unauthorized

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2023/wiki/Documentation-de-l'API)

[ Pour rappel : 



- Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
- La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
- "Pour chaque ressource, une section détaille : 
  - la description de la ressource
  - les endpoints associés et les méthodes pour y accéder
  - les éventuels paramètres disponibles
  - un exemple de requête
  - un exemple de réponse"
- L'API respecte globalement les principes REST
- Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
- Le groupe utilise un outil adéquat dédié pour tester son API lors du développement]