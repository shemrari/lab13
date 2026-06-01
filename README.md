# LAB13-Bypass-de-la-Détection-de-Root-Android-avec-Objections

analyste: chemrari maroua


## Objectifs
- **Mettre en place l’environnement d’instrumentation** : installer Objection et Frida côté PC, et vérifier que la communication avec l’environnement Android est fonctionnelle.
- **Préparer correctement l’appareil** : démarrer `frida-server` et s’assurer que les ports/adresses requis sont atteints avant de lancer Objection.
- **Lancer l’instrumentation sur l’app cible** : démarrer Objection et injecter les scripts/configurations nécessaires pour agir sur les appels liés à la détection de root.
- **Valider le bypass** : confirmer, via les retours console/logs et/ou le comportement de l’application, que les vérifications de root sont contournées.
- **Rendre la procédure reproductible** : automatiser l’injection au démarrage afin d’éviter les manipulations manuelles et garantir une exécution cohérente.


## Étape 1 — Installer Objection et Frida côté PC


<img width="950" height="371" alt="image" src="https://github.com/user-attachments/assets/7ce0297d-e5d9-4552-8da5-65bb5df39011" />

**Description (image 1)** : Cette capture illustre la phase de préparation sur le **PC** : ouverture de la console/terminal et démarrage de l’installation/configuration des outils nécessaires. Objectif : être en mesure d’exécuter **Objection** et d’avoir **Frida** disponible pour piloter l’appareil.

<img width="222" height="41" alt="image" src="https://github.com/user-attachments/assets/404b082b-9097-4477-af19-002059483740" />

**Description (image 2)** : Cette image correspond à la vérification qu’un prérequis est correctement installé (généralement la présence de la brique logicielle attendue côté PC). Si l’étape échoue, on ne pourra pas lancer ensuite les scripts/commandes d’instrumentation.

<img width="433" height="158" alt="image" src="https://github.com/user-attachments/assets/2fc5352f-ffce-4c15-b453-b56fee29c759" />

**Description (image 3)** : Ici, on exécute typiquement une commande d’installation ou de configuration permettant de rendre Objection/Frida opérationnels. À ce stade, le but est d’obtenir une installation **sans erreurs** et prête à être utilisée.

<img width="932" height="477" alt="image" src="https://github.com/user-attachments/assets/97de38e3-e87f-4f5b-abd3-2163d407faf5" />

**Description (image 4)** : Cette capture montre l’avancement ou le résultat d’une configuration importante (par exemple un script, un binaire, ou une étape d’initialisation). On s’assure que la commande se termine proprement et que l’environnement PC est prêt pour la suite.

<img width="398" height="492" alt="image" src="https://github.com/user-attachments/assets/cd2b6155-3592-489d-b217-2c85ac8c4f8c" />

**Description (image 5)** : Cette étape permet de confirmer que les outils installés fonctionnent correctement sur le PC (ex: vérification via commande/affichage de l’aide/version). La communication avec l’appareil ne sera possible qu’après cette validation.

<img width="525" height="488" alt="image" src="https://github.com/user-attachments/assets/982612e0-11c6-499a-8dfc-9fda4f2d9a4f" />

**Description (image 6)** : Cette capture illustre une étape de test “côté PC” : s’assurer que Frida/Objection sont exécutables et que les commandes sont reconnues. Si une commande n’est pas trouvée, il faut corriger le PATH ou la configuration.

<img width="347" height="70" alt="image" src="https://github.com/user-attachments/assets/747141c3-7ff9-4a1a-a7f8-0cebad90e91a" />

**Description (image 7)** : Ici, on voit le point final de l’étape 1 : l’environnement PC est prêt. On peut passer à l’**Étape 2** (préparer l’appareil et démarrer `frida-server`) avec une base installée et validée.


## Étape 2 — Préparer l’appareil et démarrer frida-server


<img width="414" height="122" alt="image" src="https://github.com/user-attachments/assets/63e401d2-f3f7-4cce-b2fe-a622b0ecc138" />


<img width="284" height="46" alt="image" src="https://github.com/user-attachments/assets/0314fcc4-7522-4a6b-855b-64eaffd3cdc1" />


<img width="647" height="29" alt="image" src="https://github.com/user-attachments/assets/e0407e99-1d72-4607-91d5-0217b1da161f" />


<img width="392" height="491" alt="image" src="https://github.com/user-attachments/assets/8f11e9a9-7637-4ea0-8140-4cabfe8c8a34" />


## Étape 3 — Démarrer Objection sur l’app cible


<img width="317" height="167" alt="image" src="https://github.com/user-attachments/assets/951e795c-acd8-412a-b16d-60a26ad8c269" />

## Étape 4 — Que fait android root disable ?

Objection utilise des hooks via Frida afin de modifier le comportement des applications et masquer les signes de root.

Cette commande permet de simuler un environnement Android « normal » en interceptant les vérifications système utilisées par les applications. Elle bloque notamment la détection de fichiers ou de commandes liés au root (comme su), et peut également tromper certaines bibliothèques de sécurité (par exemple RootBeer) pour qu’elles indiquent que l’appareil n’est pas rooté.

## Étape 5 — Valider le bypass

<img width="527" height="494" alt="image" src="https://github.com/user-attachments/assets/17be1300-8025-42f5-9d5d-d83f7dd600a1" />

<img width="437" height="176" alt="image" src="https://github.com/user-attachments/assets/61d76047-d59e-4d17-9742-712f4f4a1d0a" />

## Étape 6 — Automatiser : injection au démarrage avec plusieurs commandes

<img width="613" height="164" alt="image" src="https://github.com/user-attachments/assets/2f9bcd57-3aa7-4152-9776-710cc77b1cf8" />





##  conclusion
Le contournement de la détection de root sur Android repose principalement sur **l’interception dynamique** des mécanismes utilisés par les applications pour vérifier l’intégrité de l’environnement. Grâce à **Objection** et **Frida**, il devient possible de masquer les indices associés au root en **modifiant les réponses** des fonctions de vérification pendant l’exécution de l’application.

En revanche, il est essentiel de comprendre que ces techniques **ne “suppriment” pas réellement le root du système** : elles trompent l’application cible en lui faisant croire que l’environnement est “normal”. Cette approche est surtout utilisée à des fins de **test, d’audit de sécurité et de recherche**, afin d’évaluer la robustesse des applications face à des environnements modifiés.

