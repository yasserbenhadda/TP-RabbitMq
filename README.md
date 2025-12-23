# Configuration RabbitMQ

Ce document contient les captures d'écran de la configuration RabbitMQ.

## Captures d'écran

### 1. Vue d'ensemble de la file d'attente (2iteQueue)
Cette capture montre l'interface de gestion d'une file d'attente spécifique nommée `2iteQueue`. On peut y voir qu'il y a **1 message prêt** (Ready) et que la file est de type "classic" et durable.
![Configuration 1](Capture%20d’écran%202025-12-23%20141633.png)

### 2. Réception et contenu du message
Cette image illustre l'action de récupérer un message depuis la file via l'interface ("Get Message"). Le payload du message affiche : **"Hi I'm Oussama from RabbitMQ WebUI"**, et il provient de l'échange `2iteExchange`.
![Configuration 2](Capture%20d’écran%202025-12-23%20141707.png)

### 3. Liste des Échanges (Exchanges)
Cette vue présente la liste des échanges disponibles. On y voit notamment l'échange personnalisé **`2iteExchange`** de type `direct`, créé pour ce TP.
![Configuration 3](Capture%20d’écran%202025-12-23%20141736.png)
