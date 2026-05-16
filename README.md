La base **Épicéa de l’INRS** n’est pas une simple collection de rapports bruts. C’est une base nationale anonymisée de cas d’accidents du travail du régime général, orientée prévention. Elle documente notamment le contexte, le déroulement, les conséquences et les mesures préconisées après analyse. La version publique contient environ **23 000 cas**, et la base complète environ **27 600 cas** selon l’INRS ; certains documents récents indiquent une description des accidents graves ou mortels avec **81 variables** et un récit anonymisé. ([INRS][1])

Donc l’utilité d’un chatbot serait plus forte que pour des PDF hétérogènes.

## Ce que le chatbot pourrait vraiment apporter

### 1. Interroger Épicéa en langage naturel

Au lieu d’utiliser seulement des filtres classiques, un utilisateur pourrait demander :

> “Quels accidents ressemblent à une intervention de maintenance sur machine non consignée ?”

ou :

> “Trouve des cas de chute de hauteur dans le BTP avec défaut d’organisation du travail.”

Le chatbot pourrait combiner :

* recherche par mots-clés ;
* recherche sémantique ;
* filtres structurés Épicéa ;
* résumé des cas similaires.

C’est probablement le premier cas d’usage à développer.

### 2. Produire des fiches REX

À partir d’un ou plusieurs cas Épicéa, le chatbot peut générer une fiche de retour d’expérience :

* situation de travail ;
* événement accidentel ;
* facteurs contributifs ;
* conséquences ;
* mesures de prévention ;
* questions à poser en entreprise ;
* points de vigilance.

Très utile pour les formations, les causeries sécurité, les CSSCT, les préventeurs, les Carsat/Cramif/CGSS, ou les services HSE.

### 3. Faire de l’analyse transversale

Comme Épicéa contient des variables structurées et des récits, on peut croiser les deux.

Exemples :

> “Quels facteurs reviennent le plus dans les accidents de maintenance ?”

> “Dans les cas de machines dangereuses, quelles mesures de prévention sont les plus fréquentes ?”

> “Quels métiers apparaissent souvent dans les malaises mortels ?”

C’est un bon terrain pour combiner **LLM + statistiques + NLP classique**.

### 4. Construire un assistant de prévention

Le chatbot pourrait répondre à une entreprise :

> “Je dois intervenir dans une cuve pour nettoyage. Quels accidents similaires existent dans Épicéa et quelles précautions ressortent ?”

Réponse attendue :

* cas similaires ;
* synthèse des risques ;
* facteurs aggravants ;
* mesures issues des cas ;
* limites de la réponse.

Il ne faut pas qu’il devienne un “oracle réglementaire”. Il doit rester un outil d’aide au retour d’expérience.

### 5. Aider à coder/classer de nouveaux accidents

Si vous avez de nouveaux récits, le chatbot peut suggérer une classification proche du modèle Épicéa :

* type d’accident ;
* activité ;
* agent matériel ;
* lésion ;
* siège de lésion ;
* circonstances ;
* facteurs contributifs ;
* mesures préconisées.

Cela peut servir à homogénéiser la saisie.

## Architecture adaptée à Épicéa

Je ferais une architecture en deux couches :

### Couche 1 — Données structurées

Exploitation des champs Épicéa :

* secteur ;
* profession ;
* âge ;
* sexe ;
* type d’accident ;
* agent matériel ;
* gravité ;
* circonstances ;
* mesures préconisées ;
* facteurs d’accident ;
* date ou période ;
* localisation générique si disponible.

Cette couche sert aux filtres, statistiques et tableaux de bord.

### Couche 2 — Récits textuels

Indexation des récits anonymisés avec embeddings + recherche hybride.

Cette couche sert à :

* trouver des cas similaires ;
* résumer ;
* comparer ;
* extraire des facteurs ;
* générer des fiches REX.

Le chatbot doit toujours pouvoir dire :
**“Je m’appuie sur les cas Épicéa suivants…”**

Sans source, pas de confiance.

## Les meilleurs cas d’usage, par priorité

| Priorité | Cas d’usage                             | Valeur                   |
| -------: | --------------------------------------- | ------------------------ |
|        1 | Recherche de cas similaires             | Très forte               |
|        2 | Fiche REX automatique                   | Très forte               |
|        3 | Synthèse par thème de risque            | Forte                    |
|        4 | Classification de nouveaux récits       | Forte                    |
|        5 | Analyse des causes récurrentes          | Forte mais plus délicate |
|        6 | Recommandation de mesures de prévention | Utile, mais à encadrer   |
|        7 | Chatbot réglementaire                   | À éviter ou séparer      |

## Point important : Épicéa n’est pas une base statistique exhaustive

Il faut être prudent. Épicéa contient des accidents graves, mortels ou significatifs pour la prévention ; ce n’est pas nécessairement un échantillon représentatif de tous les accidents du travail. Une fiche Aviesan précise notamment qu’elle ne contient pas les accidents de trajet, ni les maladies professionnelles, ni des statistiques globales d’accidents ou de maladies professionnelles. ([Portail Épidémiologie - France][2])

Donc le chatbot ne devrait pas répondre :

> “Le risque le plus fréquent en France est…”

Il devrait plutôt dire :

> “Dans les cas Épicéa analysés…”

C’est une distinction essentielle.

## Le produit le plus intéressant

À mon avis, le meilleur produit serait :

> **Un assistant REX prévention basé sur Épicéa.**

Fonctions principales :

1. recherche de cas similaires ;
2. synthèse sourcée ;
3. fiche REX ;
4. extraction des facteurs d’accident ;
5. comparaison entre familles de risques ;
6. génération de supports de sensibilisation ;
7. aide au codage de nouveaux cas.

## Exemple de réponse idéale du chatbot

Question utilisateur :

> “Quels enseignements tirer des accidents de maintenance sur machines ?”

Réponse du chatbot :

> “Dans les cas Épicéa correspondant à la maintenance sur machines, les facteurs récurrents sont : absence ou insuffisance de consignation, intervention en mode dégradé, accès à une zone dangereuse, protection neutralisée, pression de production, manque de procédure claire. Les mesures fréquemment préconisées portent sur la consignation, la suppression des accès dangereux, la formation, la vérification des modes opératoires et l’intégration de la maintenance dès la conception.”

Puis il affiche les cas utilisés, pas seulement une synthèse.

## Conclusion

Avec Épicéa, le chatbot a une vraie légitimité : il ne serait pas un gadget conversationnel, mais une interface intelligente de **capitalisation du retour d’expérience accidentel**.

La bonne formulation du projet serait :

> **“Créer un assistant d’exploitation de la base Épicéa pour rechercher, comparer, synthétiser et transformer les accidents du travail en actions de prévention.”**

Le point dur ne sera pas le chatbot.
Le point dur sera la **qualité du pipeline documentaire**, la **traçabilité des réponses** et la **prudence méthodologique** sur ce qu’on peut ou non conclure à partir d’Épicéa.

[1]: https://www.inrs.fr/publications/bdd/epicea.html?utm_source=chatgpt.com "Epicea - Publications et outils"
[2]: https://epidemiologie-france.aviesan.fr/fr/epidemiologie-france/fiches/french-individual-database-on-work-accidents?utm_source=chatgpt.com "Base de données individuelle française sur les accidents du ..."



Un **assistant REX prévention**, c’est un chatbot spécialisé dans le **retour d’expérience accidentel**.

REX = **retour d’expérience**.


```text
Quels accidents similaires ont déjà eu lieu ?
Pourquoi sont-ils arrivés ?
Quels facteurs reviennent souvent ?
Quelles barrières de prévention étaient absentes ou insuffisantes ?
Quelles mesures peut-on envisager pour éviter un accident comparable ?
```

## Exemple concret

Un utilisateur écrit :

> Je prépare une intervention sur toiture avec pose de pare-vapeur. Quels accidents similaires existent ?

L’assistant REX prévention répondrait :

```text
J’ai trouvé plusieurs cas Épicéa proches :
- chute à travers un pare-vapeur ;
- chute entre façade et échafaudage ;
- chute depuis échafaudage roulant ;
- chute lors d’un accès en toiture.

Facteurs récurrents :
- protections collectives incomplètes ;
- absence de protection en sous-face ;
- moyen d’accès non sécurisé ou non identifié ;
- formation insuffisante ;
- travail seul ou intervention improvisée.

Points de prévention à vérifier :
- accès sécurisé ;
- continuité des garde-corps ;
- protection contre les chutes vers l’intérieur ;
- vérification de l’échafaudage ;
- formation des intervenants ;
- procédure claire avant intervention.
```

Et il cite les fiches utilisées.

## Ce que ce n’est pas

Ce n’est pas seulement :

```text
un moteur de recherche dans Épicéa
```

Et ce n’est pas non plus :

```text
un conseiller juridique ou réglementaire automatique
```

Il ne doit pas dire : “la réglementation impose X” sauf s’il a une source réglementaire fiable séparée.

Son rôle principal est :

```text
capitaliser les accidents passés pour aider à prévenir les suivants
```

## Fonctions typiques

Un bon assistant REX prévention ferait :

1. **Recherche de cas similaires**
   “Montre-moi des accidents liés aux échafaudages roulants.”

2. **Synthèse de familles d’accidents**
   “Quels facteurs reviennent dans les chutes de hauteur en BTP ?”

3. **Fiche REX automatique**
   Il transforme une fiche Épicéa en support clair :

   * situation ;
   * événement ;
   * facteurs ;
   * conséquences ;
   * mesures de prévention ;
   * questions à poser sur le terrain.

4. **Aide à l’analyse d’un nouveau cas**
   L’utilisateur décrit un accident ou une situation dangereuse, et l’assistant cherche des cas proches.

5. **Préparation de causeries sécurité**
   Il génère un support de sensibilisation à partir de cas réels anonymisés.

6. **Analyse transversale**
   “Quels facteurs sont communs aux accidents impliquant échafaudage + absence de formation ?”

## Exemple de fiche REX produite

```text
Fiche REX — Chute depuis échafaudage roulant

Situation :
Un peintre intervient en rénovation dans une résidence privée. Il utilise un échafaudage roulant pour poncer un plafond.

Événement :
Il chute de l’échafaudage. Sa tête percute un meuble situé sous la zone de travail.

Conséquences :
Traumatisme crânien et perte de connaissance temporaire.

Facteurs explicites :
- absence de formation au montage et à l’utilisation de l’échafaudage ;
- échafaudage monté de manière non conforme ;
- absence de garde-corps.

Facteurs à valider :
- absence de contrôle avant utilisation ;
- présence d’obstacles dans la zone de chute.

Mesures à envisager :
- former les salariés au montage et à l’utilisation ;
- vérifier la conformité de l’échafaudage avant usage ;
- installer les garde-corps ;
- dégager la zone sous l’échafaudage.

Source :
Fiche Épicéa n° 27796.
```

## Pourquoi c’est utile

Parce que les rapports Épicéa sont riches, mais difficiles à exploiter manuellement à grande échelle.

L’assistant REX prévention sert à transformer :

```text
30 000 récits d’accidents
```

en :

```text
mémoire opérationnelle de prévention
```

Autrement dit : il aide un préventeur, un formateur, un responsable HSE ou un manager à trouver rapidement les enseignements utiles dans les accidents déjà survenus.


## Destinataires principaux

1. Préventeurs / IPRP / responsables HSE


Ils utilisent l’application pour :

préparer une analyse de situation
retrouver des cas REX proches
identifier des facteurs contributifs
préparer une fiche prévention
préparer une causerie sécurité
formuler des questions terrain

2. Encadrants de proximité

Chefs d’équipe, chefs d’atelier, conducteurs de travaux, responsables maintenance, responsables production.

Ils utilisent l’application avant une intervention pour vérifier :

les risques principaux
les points de vigilance
les questions à poser à l’équipe
les conditions d’arrêt
les mesures minimales avant démarrage

3. Formateurs sécurité

Ils peuvent s’en servir pour construire :

des causeries
des supports de sensibilisation
des études de cas
des exercices à partir de situations réelles

4. CSE / CSSCT

Utilisation possible pour préparer :

une visite terrain
une analyse d’accident
une discussion sur le DUERP
une réunion sécurité
Destinataires secondaires

5. Dirigeants de PME / responsables d’établissement

Surtout dans les petites structures sans service HSE complet.

L’application peut les aider à passer de :

"on sait qu’il y a un risque"

à :

"voici les cas similaires, les facteurs à vérifier et les questions à poser"

6. Services de santé au travail

Médecins du travail, ergonomes, infirmiers, techniciens HSE.

Utilisation utile pour :

repérer des familles de risques
préparer une intervention en entreprise
alimenter une discussion prévention

7. Contrôleurs / assureurs / Carsat / organismes de prévention

Pas forcément comme outil de décision officiel, mais comme outil d’aide à la préparation :

analyse thématique
repérage de risques récurrents
préparation d’un échange avec l’entreprise