# Rapport de TP – Apprentissage par imitation avec LeRobot
**Nom, prénom :** Tosunoglu Sergen

**Système d'exploitation et processeur :** Windows 11, AMD Ryzen 7 9800X3D , NVIDIA GeForce RTX 5070 Ti

**Durée de l'entraînement de la partie 3 sur votre machine :** 3 minutes et 16 secondes d'après le terminal

<!--
Ceci est un commentaire Markdown : il n'apparaît pas quand GitHub affiche le fichier.

PETIT AIDE-MÉMOIRE MARKDOWN
- Titres :            # Titre 1   ## Titre 2   ### Titre 3
- Gras, italique :    **gras**   *italique*
- Liste à puces :     une ligne commençant par "- "
- Liste numérotée :   une ligne commençant par "1. "
- Lien :              [texte du lien](https://adresse.fr)
- Image :             ![description de l'image](images/mes_demos/trajectoires.png)
                      (le chemin est relatif au dossier rapport/, où se trouve ce fichier)
- Code dans le texte : `lerobot-train`
- Bloc de code :      trois accents graves ``` avant et après le bloc
- Formule :           $\text{époques} = \frac{\text{itérations} \times \text{lot}}{\text{nombre de pas de temps}}$
- Tableau :
                      | Colonne 1 | Colonne 2 |
                      |---|---|
                      | a | b |
- Citation :          une ligne commençant par "> "
- Paragraphe :        laissez une ligne vide entre deux paragraphes

Pour voir le rendu avant d'envoyer : dans VS Code, ouvrez ce fichier puis Ctrl+Maj+V (Cmd+Maj+V sur Mac).
-->

## Partie 1 – Découvrir la tâche et les démonstrations

### Q1

Le dataset lerobot/pusht_keypoints contient 206 épisodes de démonstration, soit un total de 25 650 pas de temps, enregistrés à une fréquence de 10 Hz.

La durée moyenne des démonstrations est de 12,5 secondes, avec une durée minimale de 4,9 secondes et une durée maximale de 24,6 secondes.

Les démonstrations sont de durées variables, ce qui montre que les trajectoires et le temps nécessaire pour réaliser la tâche diffèrent selon les épisodes.

![État et action au cours d'un épisode](images/pusht_keypoints/etat_et_action.png)

### Q2

Sur le graphique, on remarque que la courbe orange (action) est légèrement en avance sur la courbe bleue (état).

Cela s'explique par le fait que l'action représente la position cible que l'agent cherche à atteindre, tandis que l'état correspond à sa position réelle.

L'agent met un certain temps à rejoindre la position demandée, ce qui explique le décalage entre les deux courbes.

![État et action au cours d'un épisode](images/pusht_keypoints/etat_et_action.png)

### Q3

L'apprentissage par imitation peut être considéré comme un problème de régression supervisée.

Entrée du réseau : un vecteur de 18 valeurs représentant la position (x, y) de l'agent et les coordonnées des 8 points caractéristiques du T.

Sortie du réseau : un vecteur de 2 valeurs (x, y) correspondant à la position cible de l'agent.

Données d'entraînement : les couples observation-action provenant des 206 démonstrations humaines du dataset.

Le réseau apprend ainsi à prédire l'action à effectuer à partir de l'observation de la scène, en cherchant à reproduire les comportements de l'expert.

### Q4

Les positions initiales ne couvrent pas uniformément toute la scène.

Sur le graphique, les positions de départ de l'agent (points bleus) sont assez dispersées, tandis que les positions du centre du T (carrés gris) sont davantage concentrées dans la région centrale.

Certaines zones, notamment les bords et les coins, sont peu représentées.

Cela peut limiter la capacité de généralisation du modèle, car il risque de rencontrer des difficultés face à des configurations initiales très différentes de celles observées pendant l'entraînement.

![Positions initiales de l'agent et du T](images/pusht_keypoints/positions_depart.png)

## Partie 2 – Enregistrer ses propres démonstrations

### Q5

**Stratégie utilisée pour réaliser les démonstrations :**

Ma stratégie consiste d'abord à aligner rapidement le T avec la cible, en faisant correspondre la barre horizontale et la tige du T avec celles de la zone cible. Je commence généralement par la partie du T qui est la plus proche de sa position souhaitée, que ce soit la barre ou la tige. Ensuite, j'ajuste progressivement l'orientation du T pour obtenir le bon angle avant de le pousser directement vers la cible. À l'approche de la position finale, je ralentis mes mouvements afin d'éviter de dépasser la zone cible. Si le T dépasse légèrement ou reste mal orienté, je réalise des déplacements supplémentaires autour de l'objet pour corriger son angle et ajuster sa position.

**Cette stratégie explique les nombreux détours visibles sur le graphique des trajectoires**, car je dois régulièrement contourner le T pour le pousser dans la bonne direction et corriger son orientation. Cela se retrouve également sur la carte de chaleur : plus on s'éloigne de la région centrale, moins les positions sont fréquentées. En effet, j'effectue généralement les déplacements nécessaires à l'alignement initial assez rapidement, sans rester longtemps dans ces zones. En revanche, lorsque le T se rapproche de la cible, je prends davantage de temps pour effectuer des ajustements précis de son angle et de sa position. Cela explique la concentration plus importante des positions autour de la zone centrale et de la cible sur la carte de chaleur.



| Statistique | Dataset de référence | Mes démonstrations |
|---|---:|---:|
| Nombre de démonstrations | 206 | 20 |
| Nombre total de pas de temps | 25 650 | 3 623 |
| Fréquence d'enregistrement | 10 Hz | 10 Hz |
| Durée moyenne | 12,5 s | 18,1 s |
| Durée minimale | 4,9 s | 13,5 s |
| Durée maximale | 24,6 s | 26,8 s |
| Distance moyenne action-agent | 23,3 | 16,4 |




**Analyse des graphiques :**

**1. Durée des démonstrations**

Mes démonstrations sont en moyenne plus longues que celles du dataset de référence (18,1 s contre 12,5 s), soit une augmentation d'environ 45 %. La plupart de mes démonstrations durent entre 13 et 21 secondes, tandis que celles de référence sont principalement comprises entre 8 et 16 secondes.

Cela peut s'expliquer par des déplacements plus lents ou davantage de corrections pour positionner correctement le T.

**Durées — dataset de référence :**

![Durées du dataset de référence](images/pusht_keypoints/durees.png)

**Durées — mes démonstrations :**

![Durées de mes démonstrations](images/mes_demos/durees.png)

**2. Trajectoires de l'agent**

Mes trajectoires sont variées et comportent plusieurs détours autour de la cible. On observe de nombreux passages dans la région centrale, ce qui correspond aux repositionnements nécessaires pour orienter le T et le pousser vers la cible.

Les trajectoires de référence affichées semblent globalement plus régulières et plus espacées, mais la figure ne représente que 20 épisodes parmi les 206 disponibles.

On peut toutefois remarquer une différence importante : dans mes trajectoires, lorsque le T se rapproche de la cible, on observe de nombreuses petites trajectoires très concentrées, avec des détours serrés. Cela correspond aux ajustements fins que j’effectue en fin de démonstration pour corriger l’angle et la position du T. À l’inverse, les autres parties de mes trajectoires sont davantage espacées, car les déplacements d’approche et d’alignement initial sont réalisés plus rapidement.

Dans le dataset de référence, les trajectoires paraissent globalement plus espacées et plus régulières, ce qui peut indiquer des démonstrations plus fluides ou plus directes.

**Trajectoires — dataset de référence :**

![Trajectoires du dataset de référence](images/pusht_keypoints/trajectoires.png)

**Trajectoires — mes démonstrations :**

![Trajectoires de mes démonstrations](images/mes_demos/trajectoires.png)

**3. Positions initiales**

Dans mes 20 démonstrations, les positions initiales de l'agent et du T sont dispersées, mais certaines régions de la scène ne sont pas représentées.

Le dataset de référence présente une plus grande diversité de positions initiales, notamment pour le centre du T. Cela s'explique en partie par son nombre beaucoup plus important d'épisodes (206 contre 20).

**Positions initiales — dataset de référence :**

![Positions initiales du dataset de référence](images/pusht_keypoints/positions_depart.png)

**Positions initiales — mes démonstrations :**

![Positions initiales de mes démonstrations](images/mes_demos/positions_depart.png)
**4. Carte de chaleur**

La carte de chaleur montre que mon agent se déplace principalement autour de la zone centrale, avec plusieurs passages dans la partie inférieure de la scène.

Le centre du T reste concentré près de la cible. Comparé au dataset de référence, mon jeu de données comporte davantage de zones blanches, correspondant aux positions jamais visitées.

Cela montre que mes démonstrations couvrent moins de situations différentes, ce qui pourrait limiter la capacité de généralisation du modèle.

**Carte de chaleur — dataset de référence :**

![Carte de chaleur du dataset de référence](images/pusht_keypoints/carte_de_chaleur.png)

**Carte de chaleur — mes démonstrations :**

![Carte de chaleur de mes démonstrations](images/mes_demos/carte_de_chaleur.png)

**5. Évolution de l'état et de l'action**

Sur le graphique de l'épisode 0, on observe que la courbe orange (action visée) précède légèrement la courbe bleue (position réelle de l'agent), comme dans le dataset de référence.

Les deux courbes restent relativement proches, avec quelques décalages lors des changements rapides de direction.

La distance moyenne entre l'action et l'agent est de 16,4 unités dans mes démonstrations, contre 23,3 dans le dataset de référence. Cela suggère que les positions visées restent globalement plus proches de la position réelle de l'agent.

**État et action — dataset de référence :**

![État et action du dataset de référence](images/pusht_keypoints/etat_et_action.png)

**État et action — mes démonstrations :**

![État et action de mes démonstrations](images/mes_demos/etat_et_action.png)




Mes démonstrations sont globalement plus longues et couvrent moins de configurations que celles du dataset de référence. Cette différence s'explique notamment par ma stratégie, qui privilégie un alignement rapide au début, suivi d'ajustements plus précis près de la cible. Cela entraîne davantage de petits déplacements et de détours en fin de trajectoire. Bien que mes 20 démonstrations soient réussies, leur nombre limité et leur diversité plus faible pourraient réduire la capacité du modèle à généraliser à des situations nouvelles. Il sera donc intéressant d'observer si ces différences influencent les performances du modèle lors de l'entraînement.

### Q6

J'ai mis environ **10 minutes pour enregistrer 20 démonstrations réussies**, entre 16h19 et 16h29, sans aucune tentative ratée, soit une moyenne de 30 secondes par démonstration en comptant les manipulations et les transitions entre les épisodes.

Avant chaque démonstration, je prenais environ 10 secondes pour analyser la position du T et réfléchir à la meilleure stratégie à adopter.

La principale difficulté était de positionner correctement le T sur la cible, notamment lors des ajustements de son orientation. L'alignement initial était généralement assez rapide, mais les dernières corrections demandaient davantage de précision et de temps. Il fallait parfois contourner le T pour modifier son angle sans trop déplacer l'objet.

**Un autre problème venait des positions initiales générées par la simulation.** Il arrivait que le robot (disque bleu) apparaisse directement sur le T, avec une superposition des deux objets. Cette situation pouvait provoquer un déplacement involontaire du T dans une direction non souhaitée dès le début de la démonstration. Cela pouvait donc **fausser ou décaler la trajectoire initialement prévue**, m'obligeant à modifier ma stratégie et à effectuer des mouvements supplémentaires pour corriger la position et l'orientation du T. Ces situations pouvaient également produire des trajectoires moins optimales dans le dataset.

Pour un vrai robot, la collecte de données serait beaucoup plus coûteuse en temps et en ressources. En conservant mon rythme de collecte, **200 démonstrations nécessiteraient environ 1 h 40**, sans compter les éventuelles pauses. En pratique, il faudrait également repositionner physiquement les objets, gérer les erreurs et assurer la sécurité du matériel, ce qui augmenterait considérablement le temps nécessaire.

De plus, certaines démonstrations pourraient contenir des mouvements non optimaux, des hésitations ou des erreurs de manipulation. Il serait alors nécessaire de recommencer certaines tentatives ou de sélectionner les démonstrations les plus pertinentes pour éviter que le modèle n'apprenne des comportements inefficaces. Cela augmenterait encore davantage le coût de la collecte.

On peut donc conclure que **la collecte de démonstrations constitue une étape coûteuse de l'apprentissage par imitation**, particulièrement lorsqu'il faut obtenir plusieurs centaines d'exemples. Il est donc important de collecter des démonstrations suffisamment variées, représentatives et de bonne qualité pour permettre au modèle d'apprendre efficacement et de généraliser à de nouvelles situations.

## Partie 3 – Entraîner et évaluer une politique ACT

### Q7

Mon dataset contient 3 623 pas de temps, répartis sur 20 démonstrations.

Avec un batch_size de 64 et steps=5000, le nombre total d'exemples traités pendant l'entraînement est :

5 000 × 64 = 320 000 exemples

Le nombre d'époques équivalentes est donc :

320 000 / 3 623 ≈ 88,32 époques

Cela signifie que chaque exemple du dataset a été utilisé environ 88 fois en moyenne pendant l'entraînement.

Ce résultat correspond au nombre d'époques affiché dans le terminal à la fin de l'entraînement : epch:88.32.

Le calcul théorique et la valeur mesurée sont donc cohérents.

### Q8

L'environnement fonctionne à une fréquence de 10 Hz, soit 10 pas de simulation par seconde.

Avec chunk_size=20, le réseau prédit une séquence de 20 actions futures. Cependant, avec n_action_steps=10, il n'exécute que 10 actions avant de recalculer une nouvelle séquence.

La fréquence de prédiction est donc :

10 / 10 = 1 Hz

La politique effectue ainsi une prédiction par seconde, tout en exécutant 10 actions successives entre deux prédictions.

Avantage : cette méthode réduit le nombre d'appels au réseau et permet de produire des séquences d'actions cohérentes, ce qui peut rendre les mouvements plus fluides tout en diminuant le coût de calcul.

Inconvénient : pendant l'exécution des 10 actions, la politique agit « les yeux fermés », car elle ne prend pas en compte les nouvelles observations pour recalculer ses actions. Si le T se déplace de manière inattendue, le robot continue d'exécuter les actions prévues jusqu'à la prochaine prédiction. Cela peut entraîner des erreurs de trajectoire, notamment lors des ajustements précis près de la cible.

Il existe donc un compromis entre la fluidité et l'efficacité du calcul, d'une part, et la capacité du robot à réagir rapidement aux changements de l'environnement, d'autre part.

### Q9

| Itération | `loss` | `l1_loss` | `kld_loss` |
|---|---|---|---|
| 200 | 2,651 | 0,348 | 0,230 |
| 1000 | 0,200 | 0,192 | 0,001 |
| 5000 | 0,131 | 0,130 | 0,000 |

Pendant l'entraînement, la `loss` totale diminue fortement, passant de **2,651 à l'itération 200 à 0,131 à l'itération 5 000**.

La `l1_loss` diminue progressivement, passant de **0,348 à 0,130**, ce qui montre que le réseau apprend à prédire des actions de plus en plus proches de celles présentes dans mes démonstrations.

La `kld_loss`, quant à elle, diminue beaucoup plus rapidement, passant de **0,230 à 0,001 entre les itérations 200 et 1 000**, puis devient quasiment nulle vers la fin de l'entraînement.

Cependant, une perte d'entraînement faible ne garantit pas que la politique réussira la tâche. En effet, malgré une `l1_loss` finale de 0,130, mon modèle obtient un **taux de réussite de 0 % sur 50 épisodes**, avec une récompense maximale moyenne de 0,2815.

En observant le comportement du robot, on remarque qu'il a tout de même appris certaines étapes de ma stratégie. Il parvient notamment à aligner approximativement le T avec la cible et à le pousser vers celle-ci. Cependant, lorsqu'il doit effectuer les derniers ajustements, il a tendance à trop corriger l'orientation ou la position du T, ce qui finit par l'éloigner de la cible.

Cela montre que le modèle a appris à reproduire une partie des comportements présents dans les démonstrations, mais qu'il ne parvient pas encore à gérer correctement toutes les situations rencontrées pendant l'exécution. Les erreurs de prédiction peuvent s'accumuler et entraîner le robot dans des configurations peu représentées dans les données d'entraînement.

Enfin, le fait que la `kld_loss` devienne presque nulle suggère que le réseau exploite très peu sa **variable latente**. Ce phénomène, appelé *posterior collapse*, apparaît lorsque le décodeur apprend à prédire les actions principalement à partir des observations, sans réellement utiliser les informations de la variable latente pour représenter différentes stratégies possibles. Une KLD presque nulle constitue un indice de ce phénomène, mais ne suffit pas à le démontrer avec certitude.


### Q10


Après avoir entraîné mon modèle ACT sur mes 20 démonstrations pendant 5 000 itérations, je l'ai évalué sur 50 épisodes de l'environnement PushT.

Les résultats obtenus sont les suivants :

| Indicateur | Résultat |
|---|---:|
| Nombre d'épisodes évalués | 50 |
| Épisodes réussis | 0 |
| Taux de réussite (`pc_success`) | 0 % |
| Récompense maximale moyenne (`avg_max_reward`) | 0,2815 |
| Perte L1 finale | 0,130 |

**Analyse du comportement observé :**

En observant la vidéo de l'évaluation, je remarque que le robot ne se déplace pas de manière aléatoire. Il semble avoir appris une partie de la stratégie que j'utilisais pendant mes démonstrations.

Au début de l'épisode, le robot cherche à aligner le T avec la cible en faisant correspondre la barre et la tige du T avec celles de la zone cible. Une fois cet alignement approximatif obtenu, il pousse progressivement le T vers la cible, tout en ajustant légèrement son orientation.

Lorsque le T arrive sur la cible mais qu'il n'est pas encore parfaitement aligné, le robot tente de corriger son angle. Cependant, il finit par dépasser légèrement la position souhaitée. En essayant de corriger ce dépassement, il effectue des mouvements trop importants et repousse finalement le T trop loin de la cible.

Ce comportement montre que le modèle a appris les grandes étapes de ma stratégie, notamment l'alignement initial et le déplacement vers la cible, mais qu'il manque encore de précision dans les corrections finales.

Une explication possible est l'utilisation de l'**Action Chunking**. Comme la politique exécute 10 actions successives avant de recalculer une nouvelle séquence, elle ne peut pas réagir immédiatement aux petits changements de position ou d'orientation du T. Cela peut favoriser les dépassements et les surcorrections, particulièrement lorsque l'objet est proche de la cible.

Le nombre limité de démonstrations (20) peut également expliquer ces difficultés, car le modèle n'a pas nécessairement rencontré suffisamment de situations différentes pour apprendre à corriger précisément toutes les erreurs.

**Animation d'un épisode de ma politique ACT :**

![Comportement de ma politique ACT](images/mon_modele.gif)

**Conclusion :**

Malgré un taux de réussite de 0 % sur les 50 épisodes évalués, la politique semble avoir appris certaines étapes de ma stratégie, notamment l'alignement initial du T et son déplacement vers la cible. Cependant, elle rencontre des difficultés lors des ajustements finaux, où elle a tendance à effectuer des corrections trop importantes.

Ces résultats doivent toutefois être nuancés, car le modèle a été entraîné sur seulement 20 démonstrations, ce qui représente une quantité de données relativement faible. Il est donc possible que le réseau n'ait pas rencontré suffisamment de configurations et de situations différentes pour apprendre à corriger précisément ses erreurs.

Il serait intéressant d'entraîner le même modèle avec davantage de démonstrations, plus variées, afin de vérifier si cela améliore sa précision et son taux de réussite. On ne peut donc pas conclure que la méthode ACT est inefficace, mais plutôt que dans les conditions de cette expérience, les données et l'entraînement utilisés n'ont pas permis d'obtenir une politique suffisamment performante pour réussir la tâche.


### Q11 (facultatif)


Afin d'étudier l'influence de la durée d'entraînement, j'ai évalué ma politique ACT après 1 000 puis 5 000 itérations, sur 50 épisodes de l'environnement PushT, avec les mêmes paramètres d'évaluation.

| Indicateur | 1 000 itérations | 5 000 itérations |
|---|---:|---:|
| Loss totale | 0,200 | 0,131 |
| L1 loss | 0,192 | 0,130 |
| Taux de réussite (`pc_success`) | 0 % | 0 % |
| Récompense maximale moyenne (`avg_max_reward`) | 0,1953 | 0,2815 |
| Récompense cumulée moyenne (`avg_sum_reward`) | 20,2439 | 37,3759 |

On observe que la `loss` totale diminue de 0,200 à 0,131 entre les deux checkpoints. Cela suggère que le modèle parvient progressivement à mieux reproduire les actions présentes dans les démonstrations.

Concernant l'évaluation, **le taux de réussite reste de 0 % dans les deux cas**. Aucun des deux modèles n'a donc atteint le critère de réussite pendant les 50 épisodes évalués.

Cependant, la récompense maximale moyenne augmente de 0,1953 à 0,2815, soit environ **44 % d'augmentation**. La récompense cumulée moyenne augmente également, passant de 20,2439 à 37,3759. Ces résultats suggèrent que le modèle entraîné pendant 5 000 itérations pourrait avoir développé un comportement plus efficace pour rapprocher ou orienter le T vers la cible, même s'il ne parvient pas à terminer la tâche.

Il faut toutefois rester prudent dans cette interprétation. Une récompense moyenne plus élevée ne signifie pas nécessairement que le robot maîtrise mieux toutes les étapes de la manipulation. Il serait intéressant de comparer directement les trajectoires des deux checkpoints pour identifier les différences de comportement.

De plus, l'entraînement repose uniquement sur **20 démonstrations**, ce qui pourrait limiter la diversité des situations apprises. Cette quantité de données ne permet pas à elle seule d'expliquer les échecs, puisque d'autres facteurs, comme les paramètres du modèle ou la fréquence de recalcul des actions, pourraient également intervenir.

**En conclusion**, les résultats semblent indiquer une amélioration de certaines performances intermédiaires après 5 000 itérations, mais pas du taux de réussite. Il serait nécessaire de réaliser des expériences complémentaires, notamment avec davantage de démonstrations ou différents paramètres d'entraînement, pour déterminer dans quelle mesure ces facteurs influencent les performances finales de la politique.

## Partie 4 – Les limites de l'apprentissage par imitation

### Q12


| Modèle | Nombre d'épisodes | Taux de réussite | Recouvrement ≥ 80 % | Score moyen |
|---|---:|---:|---:|---:|
| act_pusht_10demos | 50 | 2 % | 2 % | 21 % |
| act_pusht_20demos | 50 | 0 % | 8 % | 24 % |
| act_pusht_50demos | 50 | 0 % | 12 % | 38 % |
| act_pusht_206demos | 50 | 2 % | 14 % | 42 % |
| act_pusht_206demos_long | 50 | 6 % | 72 % | 79 % |
| act_mes_demos | 50 | 0 % | 16 % | 28 % |

**1. Influence du nombre de démonstrations**

En comparant les modèles pré-entraînés sur 10, 20, 50 et 206 démonstrations, on remarque que le score moyen augmente progressivement avec la quantité de données, passant de **21 % à 42 %**. Le pourcentage d'épisodes atteignant au moins 80 % de recouvrement augmente également, passant de **2 % à 14 %**.

En revanche, le taux de réussite ne suit pas une progression régulière : il varie entre 0 % et 2 %. Cela suggère qu'un plus grand nombre de démonstrations pourrait améliorer le recouvrement de la cible, mais ne suffit pas nécessairement à permettre au modèle de réussir complètement la tâche.

**2. Influence de la durée d'entraînement**

En comparant les deux modèles utilisant 206 démonstrations, on observe des différences importantes entre celui entraîné sur 5 000 itérations et celui entraîné sur 30 000 itérations.

Le score moyen passe de **42 % à 79 %**, tandis que le pourcentage d'épisodes atteignant au moins 80 % de recouvrement augmente de **14 % à 72 %**. Le taux de réussite progresse également de **2 % à 6 %**, mais reste relativement faible.

Ces résultats suggèrent que, dans cette expérience, prolonger l'entraînement pourrait contribuer à améliorer sensiblement la capacité du modèle à rapprocher et à orienter correctement le T vers la cible. Toutefois, il ne semble pas suffisant pour garantir une réussite régulière.

**3. Quelles améliorations envisager pour obtenir une politique plus fiable ?**

Plusieurs pistes pourraient être étudiées :

- **Augmenter la quantité et la diversité des démonstrations :** collecter davantage de trajectoires avec différentes positions initiales, orientations du T et stratégies de manipulation. Il serait particulièrement intéressant d'inclure des situations où le T est déjà proche de la cible, afin d'entraîner davantage le modèle aux ajustements finaux.
- **Améliorer la qualité des données :** limiter les mouvements inutiles ou imprécis, tout en conservant des démonstrations de correction d'erreurs. Cela pourrait aider le modèle à apprendre des comportements plus adaptés lorsqu'il s'écarte de la trajectoire souhaitée.
- **Adapter les paramètres du modèle :** expérimenter différentes valeurs de `chunk_size` et de `n_action_steps`. Par exemple, réduire le nombre d'actions exécutées sans nouvelle observation pourrait permettre au robot de réagir plus fréquemment aux changements de position du T, notamment près de la cible.
- **Optimiser l'entraînement :** tester davantage d'itérations, différents taux d'apprentissage et éventuellement une architecture ou une politique alternative. Il serait également utile d'évaluer régulièrement le modèle sur des épisodes indépendants pour déterminer si les modifications améliorent réellement ses performances.

**Conclusion :**

Les résultats semblent indiquer que l'augmentation du nombre de démonstrations et de la durée d'entraînement peut contribuer à améliorer les performances intermédiaires du modèle, notamment le recouvrement de la cible. Cependant, même le modèle obtenant les meilleurs résultats n'atteint que 6 % de réussite sur les 50 épisodes évalués.

Il serait donc intéressant d'étudier simultanément la diversité des données, la précision des démonstrations et les paramètres de contrôle du modèle afin de déterminer quelles modifications pourraient permettre d'obtenir une politique plus fiable. Ces hypothèses nécessiteraient des expérimentations supplémentaires pour être confirmées.

### Q13


| Indicateur | Modèle de référence (20 démos) | Mon modèle (20 démos) |
|---|---:|---:|
| Nombre de démonstrations | 20 | 20 |
| Itérations d'entraînement | 5 000 | 5 000 |
| Taux de réussite | 0 % | 0 % |
| Recouvrement ≥ 80 % | 8 % | 16 % |
| Score moyen | 24 % | 28 % |

**Comparaison des performances :**

Sur les 50 épisodes évalués, mon modèle obtient un score moyen légèrement supérieur à celui du modèle de référence (28 % contre 24 %). Il atteint également au moins 80 % de recouvrement dans 16 % des épisodes, contre 8 % pour le modèle de référence.

Cependant, les deux modèles obtiennent un taux de réussite de 0 %. Mon modèle semble donc légèrement meilleur sur les deux indicateurs intermédiaires, mais **aucun des deux ne parvient à réussir complètement la tâche** dans les conditions de cette évaluation.

**Durée et régularité des démonstrations :**

Mes 20 démonstrations durent en moyenne 18,1 secondes, contre 12,5 secondes pour l'ensemble des 206 démonstrations de référence. Cette dernière valeur ne correspond pas nécessairement aux 20 démonstrations utilisées pour entraîner `act_pusht_20demos`. La comparaison des durées doit donc être interprétée avec prudence.

En observant mes trajectoires, on remarque plusieurs détours et de petits déplacements concentrés près de la cible. Ces mouvements correspondent à ma stratégie, qui consiste à aligner rapidement le T, puis à ralentir pour ajuster précisément son orientation et sa position.

Ces corrections pourraient fournir au réseau des exemples utiles pour les phases finales de manipulation. Cependant, des changements fréquents de direction pourraient également rendre l'apprentissage plus difficile, notamment si des observations similaires sont associées à des actions différentes.

**Stratégie de manipulation :**

Pendant mes démonstrations, je cherche généralement à aligner la barre et la tige du T avec celles de la cible avant de pousser progressivement l'objet vers sa position finale.

Lors de l'évaluation, j'ai observé que mon modèle semblait reproduire certaines étapes de cette stratégie, notamment l'alignement initial et le déplacement vers la cible. Il rencontrait cependant des difficultés lors des corrections finales, avec une tendance à dépasser la position souhaitée.

Il est possible que cette stratégie relativement constante ait facilité l'apprentissage de certains comportements, sans que les résultats permettent de le confirmer.

**Diversité des positions initiales :**

La figure `positions_depart.png` de mes démonstrations montre que les positions initiales sont variées, mais que certaines régions de la scène sont peu représentées.

Le dataset complet de référence, contenant 206 épisodes, présente une couverture plus importante. Toutefois, comme le modèle `act_pusht_20demos` n'utilise qu'un sous-ensemble de 20 démonstrations, il faudrait analyser précisément ce sous-ensemble pour comparer équitablement la diversité des positions initiales.

Les différences de répartition pourraient influencer les performances des deux modèles, notamment lorsqu'ils rencontrent des configurations peu représentées pendant l'entraînement.

**Conclusion :**
Sur les 50 épisodes évalués, mon modèle obtient un score moyen légèrement supérieur à celui du modèle de référence entraîné sur 20 démonstrations (28 % contre 24 %). Il atteint également plus souvent un recouvrement d'au moins 80 % (16 % contre 8 %). Cependant, les deux modèles conservent un taux de réussite de 0 %, ce qui ne permet pas de conclure que mon modèle est globalement plus performant.

Les différences observées pourraient notamment être liées à la durée des démonstrations, à la régularité des mouvements, aux stratégies de manipulation ou à la diversité des positions initiales. Ma stratégie, qui privilégie un alignement initial rapide suivi de corrections plus précises près de la cible, pourrait avoir influencé les comportements appris.

Toutefois, les résultats disponibles ne permettent pas d'isoler l'influence de chacun de ces facteurs. Une comparaison directe des deux ensembles de 20 démonstrations et des évaluations supplémentaires seraient nécessaires pour mieux comprendre l'origine des différences de performances.
**Figures utilisées pour la comparaison :**

![Trajectoires de mes démonstrations](images/mes_demos/trajectoires.png)



![Positions initiales de mes démonstrations](images/mes_demos/positions_depart.png)

![Trajectoires de 20 épisodes du dataset de référence](images/pusht_keypoints/trajectoires.png)

![Positions initiales du dataset complet de référence](images/pusht_keypoints/positions_depart.png)

### Q14


Si je devais enregistrer 20 démonstrations supplémentaires pour améliorer mon modèle, je chercherais principalement à **augmenter la diversité des situations rencontrées et à améliorer la précision des mouvements**, notamment lors des ajustements finaux.

**1. Diversifier les positions et les orientations initiales**

En observant le graphique `positions_depart.png`, on remarque que mes 20 démonstrations ne couvrent pas uniformément toute la scène. Certaines régions sont peu représentées.

Je chercherais donc à privilégier des situations où le robot et le T commencent dans des positions ou des orientations différentes de celles déjà rencontrées. Cela pourrait permettre au modèle d'apprendre davantage de configurations et de mieux réagir face à des situations nouvelles.

**2. Modifier ma stratégie pour aligner le T pendant son déplacement**

Dans mes premières démonstrations, je procédais généralement en plusieurs étapes : j'alignais d'abord le T avec la cible, je le poussais ensuite vers celle-ci, puis j'effectuais des corrections finales pour ajuster son angle et sa position.

Pour les 20 démonstrations supplémentaires, j'essaierais plutôt **d'amener directement le T vers la cible tout en ajustant progressivement son orientation pendant le déplacement**. L'objectif serait de faire correspondre la barre et la tige du T avec celles de la cible au fur et à mesure de son approche, sans attendre la fin pour corriger son angle.

Cette approche pourrait permettre de réduire le nombre de repositionnements et de détours nécessaires en fin de trajectoire. Elle pourrait également produire des mouvements plus continus et limiter les risques de dépassement de la cible.

**3. Améliorer les corrections près de la cible**

Sur le graphique `trajectoires.png`, on observe de nombreux petits détours concentrés près de la cible. Cela correspond aux ajustements que j'effectuais pour corriger l'orientation et la position du T.

Lors de l'évaluation, j'ai remarqué que mon modèle semblait reproduire certaines étapes de cette stratégie, mais qu'il avait tendance à trop corriger ses mouvements en fin de trajectoire, ce qui pouvait éloigner le T de la cible.

J'essaierais donc d'effectuer des corrections plus progressives et mieux contrôlées, en ralentissant davantage à l'approche de la position finale. Cela pourrait fournir au modèle des exemples de manipulations plus précises.

**4. Améliorer la couverture et la cohérence des trajectoires**

La carte de chaleur montre que certaines régions sont beaucoup plus fréquentées que d'autres, notamment autour de la cible, où je passe davantage de temps à effectuer des ajustements.

Je chercherais à enregistrer des trajectoires dans des configurations moins représentées, tout en évitant les détours inutiles.

Je conserverais une certaine cohérence dans ma nouvelle stratégie, en privilégiant des mouvements directs et progressifs. Cependant, je garderais également quelques démonstrations de correction d'erreurs, car le robot pourrait rencontrer des situations imprévues pendant l'exécution.

**Conclusion :**

Avec 20 démonstrations supplémentaires, mon objectif ne serait pas uniquement d'augmenter la quantité de données, mais aussi **d'améliorer la diversité et l'efficacité des trajectoires enregistrées**.

En particulier, j'essaierais de remplacer ma stratégie initiale, qui séparait l'alignement, le déplacement et les ajustements finaux, par une approche plus continue où le T serait orienté progressivement tout en étant poussé vers la cible.

Cette modification pourrait réduire les corrections tardives et les dépassements observés pendant l'évaluation. Toutefois, son efficacité resterait à vérifier expérimentalement en entraînant un nouveau modèle sur les 40 démonstrations et en comparant ses performances à celles du modèle initial.

### Q15


Pour tester la robustesse du modèle `act_pusht_206demos_long`, j'ai réalisé plusieurs perturbations en prenant temporairement le contrôle du robot ou en modifiant la position du T. J'ai ensuite observé si la politique parvenait à reprendre correctement la manipulation.

**1. Déplacement léger et éloignement important du robot**

J'ai d'abord déplacé légèrement le robot pendant qu'il effectuait une action. Après avoir relâché le contrôle, il continuait à se diriger vers l'endroit qu'il cherchait initialement à atteindre et semblait reprendre sa trajectoire.

J'ai ensuite effectué une perturbation plus importante en éloignant fortement le robot. Cette fois, il cherchait toujours à atteindre la même zone, mais semblait adapter son déplacement en empruntant parfois un chemin plus court depuis sa nouvelle position.

Ces observations suggèrent que la politique est capable d'adapter ses actions à la position actuelle du robot, plutôt que de suivre uniquement une trajectoire prédéfinie.

**2. Repositionnement du robot autour du T**

J'ai placé le robot à différents endroits autour du T pour observer sa réaction.

Lorsqu'il se trouvait déjà à une position permettant de corriger l'orientation du T, il commençait directement à effectuer l'alignement depuis cet endroit.

En revanche, lorsque sa position ne permettait pas de réaliser une correction utile, il se déplaçait vers un autre point de contact qui semblait mieux adapté pour pousser ou orienter le T.

Cela pourrait indiquer que le modèle a appris à choisir des points de contact en fonction de la configuration actuelle de l'objet.

**3. Modification de l'orientation du T**

J'ai également modifié directement l'orientation du T pendant l'exécution.

Le robot semblait s'adapter à cette nouvelle configuration. Il pouvait changer de position autour de l'objet, rejoindre un point de contact plus approprié et effectuer les mouvements nécessaires pour corriger son orientation.

Dans les situations testées, la politique semblait donc capable de récupérer après ce type de perturbation et de continuer à rapprocher le T de la cible.

**4. Perturbation lorsque le T atteint environ 85 à 90 % de recouvrement**

J'ai ensuite placé volontairement le T dans une position où il recouvrait déjà environ 85 à 90 % de la cible.

Contrairement aux tests précédents, le robot semblait rencontrer des difficultés. Il restait approximativement au même endroit et ne semblait plus parvenir à déterminer comment effectuer les petites corrections nécessaires pour atteindre le seuil de réussite de 95 %.

Ce comportement suggère que la politique maîtrise davantage les mouvements d'approche et d'alignement général que les ajustements très précis en fin de manipulation.

**5. Vérification sans aucune perturbation**

Pour vérifier si cette difficulté était provoquée par mes interventions, j'ai également laissé le modèle jouer normalement, sans toucher au robot ni au T.

J'ai observé un comportement similaire : le robot parvenait à déplacer et à orienter le T pour atteindre environ 85 à 90 % de recouvrement, mais rencontrait ensuite des difficultés à effectuer les derniers ajustements nécessaires pour dépasser 95 %.

Cette observation est importante, car elle suggère que les difficultés de précision finale ne sont pas uniquement liées aux perturbations.

**Interprétation — Accumulation des erreurs et décalage de distribution**

Les premiers tests montrent que le modèle semble posséder une certaine capacité de récupération après perturbation. Même lorsque le robot est déplacé ou que l'orientation du T est modifiée, il parvient généralement à adapter sa trajectoire et à reprendre une manipulation cohérente.

Cela suggère que la politique peut gérer certaines situations différentes de celles qu'elle aurait rencontrées sans intervention, ce qui pourrait limiter les effets de l'accumulation des erreurs.

Cependant, les derniers tests mettent en évidence une difficulté récurrente lorsque le T est presque correctement positionné.

Une explication possible serait que le modèle manque de précision pour prédire les très petites corrections nécessaires à ce stade. Il est également possible que les démonstrations d'entraînement ne représentent pas suffisamment certaines configurations nécessitant des ajustements fins, ou que l'exécution de plusieurs actions successives avec l'Action Chunking complique ces corrections.

Le décalage de distribution pourrait contribuer à certains échecs, mais le fait d'observer la même difficulté sans perturbation ne permet pas de l'identifier comme la cause principale.

**Conclusion :**

Dans les expériences réalisées, le modèle `act_pusht_206demos_long` semble relativement robuste aux perturbations de position du robot et d'orientation du T. Il est généralement capable de retrouver un point de contact adapté et de rapprocher l'objet de sa cible.

En revanche, sa principale difficulté observée concerne les corrections finales : le robot atteint souvent environ 85 à 90 % de recouvrement, mais semble ne plus savoir comment effectuer les ajustements supplémentaires nécessaires pour atteindre les 95 % exigés.

Cette observation est cohérente avec les résultats de l'évaluation quantitative : le modèle atteint au moins 80 % de recouvrement dans 72 % des 50 épisodes, mais ne réussit complètement la tâche que dans 6 % des cas.

Ainsi, **le modèle semble mieux maîtriser les mouvements d'approche, de repositionnement et d'alignement général que les corrections de haute précision en fin de manipulation**.

Ces résultats suggèrent une capacité de récupération face aux perturbations testées, mais ne garantissent pas une robustesse générale. Le modèle semble notamment rencontrer des difficultés lors des ajustements finaux, lorsque le T atteint environ 85 à 90 % de recouvrement. Une explication possible serait un manque d'exemples de micro-ajustements dans les données d'entraînement, ce qui pourrait limiter sa capacité à effectuer les corrections très précises nécessaires pour atteindre les 95 % de recouvrement.

### Q16


Pour étudier la capacité de généralisation du modèle `act_pusht_206demos_long`, j'ai testé trois configurations initiales : une situation proche des démonstrations d'entraînement et deux situations hors distribution, où le centre du T se trouve dans des zones blanches de la carte de chaleur.

**Test 1 — Situation familière : centre du T en (300, 345)**

Dans cette configuration, le robot parvient à rejoindre le T, à le pousser et à l'orienter vers la cible. Il atteint environ 90 % de recouvrement, mais rencontre ensuite des difficultés pour effectuer les derniers ajustements nécessaires pour atteindre les 95 %.

Ce comportement est similaire à celui observé lors de la Q15. Le modèle semble maîtriser les déplacements et l'alignement général du T, mais manque de précision dans les corrections finales.

**Test 2 — Situation jamais vue : centre du T en (105, 93)**

Dans cette configuration, le T se trouve dans une zone qui n'a pas été visitée par son centre pendant les 206 démonstrations de référence.

J'ai observé que le robot parvenait à se diriger vers le T. Cependant, une fois arrivé à proximité de l'objet, il semblait ne plus savoir où se positionner pour le pousser correctement vers la cible.

Contrairement au premier test, la difficulté apparaît donc dès la phase de manipulation, et pas uniquement lors des ajustements finaux.

**Test 3 — Situation jamais vue : centre du T en (393, 93)**

Dans cette deuxième configuration hors distribution, j'ai observé un comportement similaire au test précédent.

Le robot parvenait à rejoindre le T, mais rencontrait ensuite des difficultés pour choisir une position de contact adaptée et commencer à le déplacer efficacement vers la cible.

Cela suggère que la politique peut retrouver l'objet même dans certaines configurations jamais rencontrées, mais qu'elle ne parvient pas nécessairement à déterminer comment le manipuler correctement.

**Interprétation — Généralisation et décalage de distribution**

La comparaison des trois tests met en évidence une différence de comportement selon la position initiale du T.

Dans la situation familière, le modèle semble avoir appris une stratégie de manipulation relativement efficace, puisqu'il parvient à atteindre environ 90 % de recouvrement.

En revanche, dans les deux situations hors distribution, il arrive à rejoindre le T, mais semble incapable de trouver une stratégie de poussée adaptée.

Une explication possible est que les démonstrations d'entraînement ne contiennent pas d'exemples de manipulation du T dans ces régions de la scène. Le modèle pourrait donc avoir des difficultés à prédire les actions appropriées lorsqu'il rencontre ces configurations.

Ces observations sont cohérentes avec le phénomène de **décalage de distribution (*covariate shift*)**, puisque la politique doit agir dans des situations différentes de celles représentées pendant l'entraînement.

Cependant, il faut rester prudent : les positions initiales proches des bords peuvent également rendre la manipulation plus difficile à cause des contraintes physiques de la scène. Les résultats ne permettent donc pas d'attribuer les échecs uniquement au décalage de distribution.



## Partie 5 – Une autre famille de politiques : Diffusion Policy

### Q17



J'ai évalué les deux modèles préentraînés, `act_pusht_keypoints_200k` et `diffusion_pusht_keypoints`, sur 50 épisodes chacun. Les deux modèles ont été entraînés sur les 206 démonstrations de référence, avec 200 000 itérations d'entraînement.

Contrairement aux commandes proposées dans l'énoncé, j'ai effectué les évaluations sur GPU avec CUDA afin d'accélérer les calculs.

**1. Comparaison des performances**

| Indicateur | ACT | Diffusion Policy |
|---|---:|---:|
| Nombre d'épisodes | 50 | 50 |
| Taux de réussite | 62 % | 80 % |
| Recouvrement ≥ 80 % | 86 % | 98 % |
| Score moyen | 88 % | 97 % |
| Durée d'évaluation | 18,75 s | 39,71 s |

Diffusion Policy obtient de meilleurs résultats sur les trois indicateurs de performance. Son taux de réussite atteint 80 %, contre 62 % pour ACT, soit une différence de 18 points de pourcentage. Elle obtient également un score moyen de 97 %, contre 88 % pour ACT.

Dans les conditions de cette évaluation, Diffusion Policy semble donc plus performante pour réaliser la tâche PushT avec précision.

Toutefois, les deux modèles diffèrent également par leur taille, leur nombre d'observations utilisées et certains paramètres d'entraînement. Les résultats ne permettent donc pas d'attribuer cette différence de performance uniquement au choix de l'architecture.

**2. Comparaison des temps d'évaluation**

J'ai mesuré les durées suivantes pour 50 épisodes :

- ACT : 18,75 secondes.
- Diffusion Policy : 39,71 secondes.

ACT a donc été environ 2,12 fois plus rapide que Diffusion Policy.

Ces durées sont nettement inférieures aux estimations de l'énoncé, car j'ai utilisé le GPU avec CUDA, alors que les estimations fournies correspondent à une évaluation sur CPU.

**3. Nombre d'évaluations du réseau pour produire un chunk d'actions**

Les deux politiques prédisent des chunks de 16 actions, dont 8 sont exécutées avant une nouvelle prédiction.

Pour ACT, la génération d'un chunk nécessite une seule évaluation du réseau de prédiction. À l'inférence, la variable latente est fixée à `z = 0` et le décodeur produit directement les 16 actions.

Pour Diffusion Policy, la génération est progressive. Le modèle part d'un bruit aléatoire et applique 10 étapes successives de débruitage avec DDIM. Chaque étape nécessite une évaluation complète du réseau.

Ainsi, pour produire un chunk :

- ACT nécessite **1 évaluation du réseau**.
- Diffusion Policy nécessite **10 évaluations du réseau**.

Diffusion Policy nécessite donc davantage de passages dans son réseau pour générer une séquence d'actions. De plus, son réseau est plus volumineux, avec 249 millions de paramètres contre 40 millions pour ACT.

**4. Conséquences pour la commande en temps réel**

Dans une application robotique en temps réel, la politique doit produire ses actions suffisamment rapidement pour que le robot puisse réagir aux changements de son environnement.

ACT présente un avantage en matière de coût de calcul, puisqu'il prédit directement un chunk en un seul passage du réseau. Cela pourrait réduire la latence de prédiction et faciliter son utilisation sur du matériel disposant de ressources limitées.

Diffusion Policy nécessite davantage de calculs à chaque prédiction, ce qui pourrait augmenter la latence et limiter la fréquence de mise à jour des commandes. En contrepartie, elle obtient ici de meilleures performances de manipulation.

Il faut cependant distinguer le temps total d'évaluation de la latence réelle d'inférence. Les durées mesurées comprennent également l'exécution des épisodes dans le simulateur. Elles ne permettent donc pas de déterminer directement la fréquence maximale de commande des deux modèles.

**5. Visualisation des comportements**

Les GIF suivants permettent d'observer un épisode d'évaluation de chaque politique.

**Épisode d'évaluation d'ACT :**

![Épisode ACT](images/act_200k.gif)

**Épisode d'évaluation de Diffusion Policy :**

![Épisode Diffusion Policy](images/diffusion_policy.gif)


**Conclusion**

Sur les 50 épisodes évalués, Diffusion Policy obtient un meilleur taux de réussite et un meilleur score moyen qu'ACT, mais son évaluation nécessite environ deux fois plus de temps sur mon GPU.

Cette différence est cohérente avec le fonctionnement des architectures : ACT produit directement les actions, tandis que Diffusion Policy effectue 10 étapes de débruitage successives.

Ces résultats illustrent donc un compromis entre les performances de manipulation et le coût de calcul. Diffusion Policy semble plus efficace pour réussir la tâche PushT dans cette expérience, tandis qu'ACT présente un avantage potentiel pour les applications où la rapidité de prédiction et les ressources de calcul sont des contraintes importantes.

### Q18


![Comparaison des 20 prédictions](images/comparaison/predictions.png)

![Comparaison des trajectoires sur 8 épisodes](images/comparaison/episodes.png)

**Analyse des prédictions d'ACT :**

Sur la figure `predictions.png`, les 20 prédictions d'ACT sont entièrement superposées : une seule courbe orange est visible, correspondant à une trajectoire qui contourne le T par la droite.

Cela s'explique par le fonctionnement d'ACT à l'inférence. Bien que le modèle soit entraîné comme un auto-encodeur variationnel conditionnel (CVAE), la variable latente est fixée à `z = 0` lors de l'utilisation.

La prédiction est donc donnée par `fθ(o, 0)`. Puisque l'observation et la variable latente sont identiques à chaque appel, le modèle produit exactement le même chunk d'actions.

**Analyse des prédictions de Diffusion Policy :**

Pour Diffusion Policy, les 20 prédictions ne sont pas toutes superposées. La majorité des trajectoires contourne le T par la droite, mais certaines empruntent des chemins différents, notamment davantage vers le centre ou la gauche.

Cette variabilité provient du fonctionnement génératif du modèle. À chaque prédiction, Diffusion Policy initialise un nouveau chunk d'actions à partir d'un bruit aléatoire tiré selon une loi normale `N(0, I)`.

Ce chunk est ensuite progressivement corrigé par 10 étapes de débruitage DDIM, conditionnées par l'observation.

Ainsi, même lorsque l'observation reste identique, **le tirage d'un nouveau bruit initial peut conduire à une séquence d'actions différente**.

La variabilité ne provient donc pas d'un changement de situation initiale, mais du processus d'échantillonnage utilisé par Diffusion Policy.

**Observation des épisodes complets :**

La figure `episodes.png` montre également une différence entre les deux politiques.

Pour ACT, les trajectoires des 8 épisodes sont presque entièrement superposées et les 8 épisodes sont réussis.

Pour Diffusion Policy, les trajectoires présentent davantage de variations, notamment dans le choix du chemin pour rejoindre le T. Le modèle réussit 7 épisodes sur 8.

Ces résultats illustrent le caractère déterministe d'ACT à l'inférence et le caractère stochastique de Diffusion Policy, dans les conditions du protocole utilisé.

**Conclusion :**

Pour une même observation, ACT produit toujours la même séquence d'actions, car sa variable latente est fixée à zéro.

Diffusion Policy peut au contraire générer différentes trajectoires à partir d'une même observation, grâce au tirage aléatoire du bruit initial et au processus de débruitage.

Cette capacité pourrait être intéressante lorsque plusieurs stratégies de manipulation sont possibles. Toutefois, la diversité des prédictions ne garantit pas à elle seule une meilleure réussite, comme le montrent les résultats de cette configuration particulière.

### Q19


Sur la figure `predictions.png`, je distingue approximativement **deux modes principaux** dans les prédictions de Diffusion Policy :

- **Un premier mode**, majoritaire, dans lequel l'agent contourne le T par la droite pour rejoindre une position de poussée.
- **Un deuxième mode**, moins représenté, dans lequel l'agent emprunte une trajectoire plus à gauche, en passant davantage vers le centre de la scène.

Ces deux groupes semblent correspondre à des stratégies d'approche potentiellement admissibles, puisqu'il est possible de rejoindre le T depuis différents côtés afin de le manipuler.

Cependant, les prédictions représentent uniquement des séquences d'actions d'environ 1,5 seconde. Elles ne permettent donc pas de garantir que chaque stratégie aboutira effectivement au placement correct du T sur la cible.

La prédiction d'ACT correspond principalement **au premier mode**, celui qui contourne le T par la droite. Contrairement à Diffusion Policy, ACT produit toujours cette même trajectoire pour l'observation considérée.

Cette comparaison suggère que Diffusion Policy peut représenter plusieurs comportements possibles pour une même situation, tandis qu'ACT, avec sa variable latente fixée à zéro, sélectionne une seule trajectoire déterministe.

### Q20

1. Un prédicteur déterministe associe un seul chunk d'actions à une observation donnée. Il ne peut donc pas reproduire les deux modes de la distribution de l'expert simultanément.

   Dans cet exemple, si le modèle prédit systématiquement une trajectoire passant par la droite, il ne reproduit qu'un des deux modes, représentant 50 % de la distribution de l'expert. Il pourrait également prédire une trajectoire intermédiaire qui ne correspond à aucune des deux stratégies.

   Ainsi, pour une même observation initiale, la politique produira toujours la même prédiction et ne pourra pas reproduire la diversité des comportements de l'expert d'un épisode à l'autre.

2. En théorie, la variable latente $z$ du CVAE pourrait permettre à ACT de représenter différentes stratégies, par exemple contourner le T par la gauche ou par la droite.

   Cependant, lors de mon entraînement en Q9, j'ai observé que `kld_loss` diminuait progressivement jusqu'à devenir proche de zéro. Cela suggère que la variable latente pourrait transmettre peu d'informations au décodeur, ce qui peut être associé à un phénomène de *posterior collapse*. Cette observation concerne toutefois mon modèle entraîné sur 20 démonstrations, et ne prouve pas que le même phénomène se produit dans le modèle préentraîné utilisé ici.

   De plus, à l'inférence, on fixe systématiquement $z = 0$. La prédiction devient donc $\hat{A} = f_\theta(o, 0)$. Pour une même observation $o$, les entrées du décodeur restent identiques, ce qui explique pourquoi ACT produit toujours le même chunk d'actions.

   ACT se comporte donc ici comme un prédicteur déterministe, et l'éventuelle information contenue dans $z$ n'est pas exploitée pour diversifier les prédictions.

3. Diffusion Policy repose sur un processus d'échantillonnage aléatoire. À chaque prédiction, le modèle tire un nouveau chunk initial $A^K \sim \mathcal{N}(0,I)$, puis le transforme progressivement à travers 10 étapes de débruitage DDIM, conditionnées par l'observation $o$.

   Le bruit initial étant différent à chaque appel, le modèle peut générer différentes séquences d'actions pour une même observation.

   Si la distribution de l'expert comporte deux modes, correspondant au contournement du T par la gauche ou par la droite, le processus de débruitage peut en principe produire des trajectoires appartenant à chacun de ces modes.

   Diffusion Policy peut donc représenter une distribution multimodale, contrairement à un prédicteur déterministe. Cependant, cela ne garantit pas que tous les modes soient parfaitement appris ni reproduits avec les probabilités exactes de l'expert.

### Q21


**1. Comparaison de la variabilité des trajectoires**

![Trajectoires des épisodes pour ACT et Diffusion Policy](images/comparaison/episodes.png)

Sur la figure `episodes.png`, les huit trajectoires d'ACT sont presque entièrement superposées, tandis que celles de Diffusion Policy présentent davantage de variations.

Dans cette situation initiale, ACT réussit les 8 épisodes sur 8, contre 7 sur 8 pour Diffusion Policy. On observe que la majorité des trajectoires de Diffusion Policy suivent un chemin similaire, mais que certaines empruntent un parcours différent.

Le caractère aléatoire de Diffusion Policy ne constitue pas nécessairement un défaut. Il permet au modèle de produire différentes stratégies pour une même situation, ce qui peut être intéressant lorsque plusieurs façons de manipuler le T sont possibles.

Cependant, certaines trajectoires générées peuvent être moins efficaces que d'autres. La diversité des comportements ne garantit donc pas systématiquement une meilleure réussite.

**2. Influence de la situation initiale sur la multimodalité**

J'ai relancé `comparer_politiques.py` depuis deux configurations initiales différentes afin de vérifier si Diffusion Policy présente systématiquement plusieurs modes.

**Test A — Agent en (250, 420), T en (250, 250), angle 0**

![Prédictions du test A](images/comparaison/test_A/predictions.png)

![Trajectoires des épisodes du test A](images/comparaison/test_A/episodes.png)

Sur la figure des prédictions, les trajectoires de Diffusion Policy sont très proches les unes des autres. Elles semblent suivre une même stratégie d'approche et ne présentent pas plusieurs modes clairement distincts.

Sur la figure des épisodes, ACT réussit 0 épisode sur 8, avec un recouvrement moyen maximal de 38 %, tandis que Diffusion Policy réussit 5 épisodes sur 8, avec un recouvrement moyen maximal de 95 %.

Diffusion Policy obtient donc de meilleures performances dans cette configuration, bien que ses prédictions soient principalement regroupées autour d'un seul mode.

**Test B — Agent en (100, 350), T en (310, 250), angle 1,57**

![Prédictions du test B](images/comparaison/test_B/predictions.png)

![Trajectoires des épisodes du test B](images/comparaison/test_B/episodes.png)

Dans cette deuxième configuration, les prédictions de Diffusion Policy sont également très regroupées et semblent correspondre à une seule stratégie principale.

Les deux politiques réussissent les 8 épisodes sur 8, avec un recouvrement moyen maximal de 96 %.

Ces deux tests suggèrent que **Diffusion Policy ne produit pas systématiquement plusieurs modes distincts**. Selon la situation initiale, elle peut générer différentes stratégies ou seulement de petites variations autour d'une même trajectoire.

**3. La multimodalité suffit-elle à expliquer l'avantage de Diffusion Policy ?**

L'énoncé présente les résultats d'une évaluation sur 200 situations initiales.

Lorsque Diffusion Policy prédit plusieurs modes, elle obtient 82 % de réussite contre 62 % pour ACT, soit 20 points de différence.

Lorsqu'elle ne présente pas plusieurs modes, elle obtient 78 % contre 53 % pour ACT, soit 25 points de différence.

L'avantage de Diffusion Policy est donc du même ordre dans les deux cas. Cela suggère que **la multimodalité ne suffit pas, à elle seule, à expliquer ses meilleures performances**.

Cette observation est également cohérente avec mon test A, où Diffusion Policy obtient de meilleurs résultats qu'ACT sans présenter plusieurs modes clairement distincts.

**4. Autres facteurs pouvant expliquer les différences de performance**

D'après la section 5.2, les modèles diffèrent également sur plusieurs aspects :

- **Le nombre d'observations :** Diffusion Policy utilise les deux dernières observations, contre une seule pour ACT. Cela pourrait lui fournir davantage d'informations sur l'évolution de la situation.
- **La taille du réseau :** Diffusion Policy possède 249 millions de paramètres, contre 40 millions pour ACT. Cette capacité supérieure pourrait faciliter l'apprentissage de comportements complexes.
- **Le taux d'apprentissage :** celui de Diffusion Policy diminue progressivement selon un schéma cosinus, tandis que celui d'ACT reste constant. Cela pourrait influencer la qualité de l'optimisation.
- **La normalisation :** Diffusion Policy utilise une normalisation par minimum et maximum, tandis qu'ACT utilise la moyenne et l'écart-type.

Ces différences pourraient contribuer aux performances observées, mais il n'est pas possible de déterminer leur influence respective à partir des résultats actuels.

**5. Expérience proposée pour départager les hypothèses**

Pour identifier les facteurs qui contribuent aux différences de performance, il serait intéressant de réaliser une étude d'ablation.

On pourrait entraîner plusieurs variantes des modèles en modifiant un seul élément à la fois : le nombre d'observations, la taille du réseau, la programmation du taux d'apprentissage ou la normalisation.

Les autres conditions devraient rester aussi comparables que possible, notamment les données, le budget d'entraînement et les situations initiales d'évaluation.

On pourrait ensuite mesurer les taux de réussite et comparer les résultats sur plusieurs entraînements afin de vérifier la stabilité des différences observées.

**Conclusion :**

Les expériences montrent que Diffusion Policy génère des trajectoires variables, mais ne présente pas systématiquement plusieurs modes distincts.

Dans les deux nouvelles situations testées, ses prédictions sont principalement regroupées autour d'une même stratégie. Pourtant, elle obtient des performances égales ou supérieures à celles d'ACT.

Ces résultats suggèrent que la multimodalité n'explique pas à elle seule les meilleures performances de Diffusion Policy. D'autres différences architecturales et liées à l'entraînement pourraient également contribuer à cet avantage.

### Q22 – Conclusion

L'apprentissage par imitation permet à un robot d'apprendre des stratégies de manipulation directement à partir de démonstrations humaines, sans devoir programmer explicitement chaque mouvement.

Dans ce TP, j'ai observé que les modèles pouvaient apprendre à rejoindre le T, à choisir des points de contact et à le rapprocher de sa cible.

Cependant, leurs performances dépendent fortement de la quantité, de la qualité et de la diversité des démonstrations utilisées.

J'ai notamment constaté des difficultés lors des ajustements finaux, ainsi que dans certaines situations jamais rencontrées pendant l'entraînement, ce qui illustre les limites de généralisation et le risque de décalage de distribution.

Le choix de l'architecture joue également un rôle : ACT produit ici une trajectoire déterministe pour une même observation, tandis que Diffusion Policy peut générer plusieurs stratégies grâce à son processus d'échantillonnage.

Cette capacité à représenter une distribution multimodale peut être utile lorsqu'une tâche admet plusieurs solutions possibles.

Dans mes évaluations, Diffusion Policy obtient un meilleur taux de réussite qu'ACT (80 % contre 62 %), mais nécessite davantage de temps de calcul.

Toutefois, les expériences montrent que la multimodalité ne suffit pas à expliquer cet avantage, car les modèles diffèrent également par leur taille, leurs observations et leurs paramètres d'entraînement.

Ainsi, **une architecture plus expressive peut améliorer l'apprentissage, mais elle ne remplace pas des démonstrations représentatives et ne garantit ni la précision finale ni la robustesse dans des situations inconnues.**
