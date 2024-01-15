# Bienvenue dans la documentation des procédures en cas d'incidents!

Cette documentation concerne les différents incidents et les comportements à adopter en cas de rencontre à ceux-ci.

# 1. Outils de visualisation et d'actions
## A. Les formats
Le PCC dispose d'une multitude de formats affichant la résultante des télémesures de synthèse (communication PCC - élément):
- Le format Trains (renseignant l'état d'un train spécifique et proposant des télécommandes variées)
- Le format Stations (renseignant l'état d'un quai spécifique et de son train desservant et proposant également des télécommandes)
- Le format PA (reseignant les anomalies du Pilote Automatique)
- Le format Itinéraires (proposant des commandes et visualisation des itinéraires, cycles et séquences)

Les formats proposent des télécommandes sous la forme de boutons mais proposent principalement des voyants qui renseignent sur l'état d'un élement en particulier.

| État du voyant      | Signification                                                                                      |
|---------------------|----------------------------------------------------------------------------------------------------|
| Éteint              | Aucune réception de l'information ou élément concerné en état éteint, mais situation non anormale. |
| Allumé au vert      | Réception d'une information considérée comme normale, état de l'élément nominal.                   |
| Allumé au rouge     | Anomalie de l'élément, acquittée par un opérateur.                                                 |
| Clignotant au rouge | Anomalie de l'élément, non acquittée par l'opérateur. Il est accompagné d'un son répété.           |

> Remarque: Certains formats produisent des sons différents en cas d'alarme.

## B. Les outils annexes
D'autres outils de commandes et de visualisation sont à disposition des opérateurs:
- La Vue Rapide des Anomalies (permet de voir rapidement quelle alarme est en anomalie afin de l'acquitter)
- L'enregistreur d'état (permet de voir rapidement les changements d'états et alarmes)
- Le Tableau de Contrôle Optique (permet de voir rapidement la position des train, les itinéraire d'aiguilles, l'état des stations et l'état des sections électriques)
- La Platine Logique de Traction Principale (permet de contrôler l'énergie de traction, la fréquence de sécurité et d'autres paramètres principaux)
- La platine sonorisation (permet de consulter les appels de détresse, communiquer avec les conducteurs...)

Le TCO est pourvu d'ailleurs d'une vue des états des stations, sous forme d'un carré coloré au dessus de la station. On distingue plusieurs couleurs:

(Tableau)

# 2. Procédure réactionnelle en cas d'alarme
## A. Les types d'alarmes
Les alarmes peuvent être classés en 2 catégories: les **acquittables** et les **permanentes**.

Les alarmes acquittables sont declanchées par une anomalie ponctuelle sans un niveau de sécurité extrême. Les alarmes permanentes sont en état d'alarme tant que l'anomalie est toujours présente. Elle sont souvent declanchées par le Pilote Automatique de Ligne. Elles peuvent être de toute nature: non respect d'une télécommande, Perte de Détection Positive, alarme Logique d'Itinéraire...
Une inhibition du klaxon d'état est possible.
Une fois que le défaut disparaît, il est possible d'acquitter l'alarme pour la faire disparaître.

## B. Acquittement des alarmes
En cas d'anomalie, un opérateur ne doit pas acquitter l'alarme machinalement (sauf si l'anomalie est attendue suite à une action d'un opérateur ou agent, et dans ce cas là il est interdit d'acquitter une alarme qui ne lui concerne pas). Il doit:
- vérifier les éléments en anomalie
- lire les enregistrements d'état pour comprendre la logique de l'anomalie
- prendre les mesures adaptées pour la sécurité
- acquitter si le problème a bien été compris et saisis