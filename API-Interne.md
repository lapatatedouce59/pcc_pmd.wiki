# Bienvenue dans la documentation de l'API interne du PCC!
Cette documentation concerne actuellement seulement le fichier communicatif entre le serveur du PCC et le serveur Multijoueur. <br>
_Le repos étant très actif, si vous trouvez un bug, considérez la création d'une issue :)_

# 1. Importation du module
Vous pouvez importer le module avec la formulation NodeJS ou la formulation plus commune ES6. <br>
Exemples: <br>
> Node
```js
const pcc = require('./com');
```
> ES6
```js
import pcc from './com';
```
<br>
L'appel des fonctions se fait de manière classique. Il est cependant conseillé, pendant la phase de développement, de log les sorties de la fonction. <br>

```js
console.log(JSON.parse(pcc.foo()))
```

# 2. Réponses des fonctions
Les fonctions renvoient toujours une valeur lors de l'appel de celles-ci. C'est un Object contenant obligatoirement:
* Un code d'état HTTP (_code_)
* Le message d'état correspondant (_verbose_)
* Un message explicatif (_message_)
* Parfois, une autre valeur est envoyée, souvent un Array de valeurs correctes (et détaillées) en cas d'erreur (_reponse_)
<br>

> Exemple:
<br>

```js
console.log(JSON.parse(pcc.changeElementState('train', '119abc', 'evacUitp', 2))) //On tente de changer l'état d'un train qui n'existe pas
// Réponse attendue: { code: 404, verbose: "Not Found", message: "The train id provided does'nt corresponds to any valid train. Here is a list of valid train identifiers.", reponse: [{id: '2', ctn: 'c1402', sec: '2'},{id: '3', ctn: 'c1301', sec: '1'}]}
```

# 3. Description des fonctions
**ATTENTION: PARTIE EN RÉÉCRITURE, CERTAINES FONCTIONS SONT DEPRECIÉES!**
* ## moveTrain 
<br>

**Cette fonction permet de changer un train d'un canton selon un sens donné (1 ou 2).**
<br>
Cette fonction admet comme arguments: 
<br>

* L'ID du train concerné par le mouvement => _string_
* Le sens de marche (1 ou 2) => _int_

Node: si un itinéraire dans le bon sens est actif, le train est **automatiquement envoyé sur les cantons correspondants** quand il passe sur le canton concerné. Si un itinéraire contraire au sens de marche est actif, le train est **systématiquement envoyé sur le canton d'après**, comme un déplacement normal, en ignorant l'itinéraire.

> Exemple:
<br>

```js
pcc.moveTrain('2', 1) //Bouger le train 2 sur le sens 1
```

* ## itiInfos
<br>

**Cette fonction permet de recevoir des informations par rapport aux itinéraires / un itinéraire donné.**
<br>
Cette fonction admet comme arguments: 
<br>

* Le mode d'appel (list ou online) => _string_ => En mode list, la réponse est un Array des itinéraires sous la forme `{ code: '1201_1402', active: false, section: '1' }`. En mode online, la réponse est une Boolean qui retourne la vérité de l'activité d'un itinéraire donné (dans ce cas là il faut renseigner l'argument `code`).
* Le code de l'itinéraire (seulement si le mode est sur `code`) => _int_

> Exemple:
<br>

```js
pcc.itiInfo('list') //Avoir une liste des itinéraires de la ligne
pcc.itiInfo('online', '1201_1401') //Savoir si l'itinéraire 1201_1401 est en ligne.
```

* ## changeElementState
<br>

**Cette fonction permet de changer la valeur d'un état d'un élement par un autre.**
<br>
Cette fonction admet comme arguments: 
<br>

* L'élement soumis au changement (train ou station) => _string_
* L'identifiant (train) / le nom (station) de l'élement sujet au changement => _string_
* L'état à changer => _string_
* La nouvelle valeur de l'état cible (2 si anomalie, true si normal, false si éteint) => _int_ ou _boolean_

> Exemple:
<br>

```js
pcc.changeElementState('station', 'MSTO V1', 'DSO', true) //Changer l'état DSO en actif sur la station MSTO V1.
pcc.changeElementState('train', '2', 'doorsOpenedPV', false) //Changer l'état de l'ouverture porte véhicule en inactif sur le train 2.
```

### Tableau des états disponibles pour les trains:
| État                  | Nom                          | Valeurs              | Signification                                                                                                   |
|-----------------------|------------------------------|----------------------|-----------------------------------------------------------------------------------------------------------------|
| doorsOpenedPV         | PV OUVERTES                  | `false`, `true`      | Indique que les portes du véhicule sont toutes ouvertes                                                         |
| doorsClosedPV         | PV FERMÉES                   | `false`, `true`      | Indique que les portes du véhicule sont toutes fermées                                                          |
| trainSecurised        | VÉHICULE INSCRIT             | `false`, `true`      | Indique que le train est à l’arrêt en ZOPP                                                                      |
| inZOPP                | TRAIN EN ZOPP                | `false`, `true`      | Indique que le train est contrôlé en ZOPP                                                                       |
| failedStop            | STATION RATÉE (POST ZOPP)    | `false`, `2`         | Indique que le train s’est arrêté après la ZOPP alors qu’il devait desservir la station.                        |
| secureStop            | ARRÊT SECOURS (PRE ZOPP)     | `false`, `2`         | Indique que le train s’est arrêté avant la ZOPP alors qu’il devait desservir la station.                        |
| trainEssai            | TRAIN EN ESSAI               | `false`, `true`      | Indique que le train va desservir la station en n’ouvrant que les PV.                                           |
| trainIOP              | TRAIN EN IOP                 | `false`, `true`      | Indique que le train arrivant est soumis à une Interdiction d’Ouverture des Portes.                             |
| forbiddenStart        | INTERDICTION DÉPART VÉHICULE | `false`, `2`         | Indique qu’une sécurité empêche le train de quitter le quai. Il restera obligatoirement portes ouvertes.        |
| trainEvac             | EVACUATION                   | `false`, `2`         | Indique qu’une poignée d’évacuation a été tirée dans le train.                                                  |
| trainEmCall           | APPEL PHONIE                 | `false`, `2`         | Indique qu’un appel d’urgence a été actionné dans le train / quai.                                              |
| lsvDef                | DÉFAUT LSV                   | `false`, `2`         | Indique que la communication entre le train et le quai est impossible ou défectueuse.                           |
| blockDef              | DÉFAUT BLOCAGE               | `false`, `2`         | Indique que le PAS, l’UCA ou le PCC ont ordonnés un blocage de la rame à quai mais qu’il n’a pas été effectif.  |
| defCdeOuvPV           | DEF. CDE. OUV. PV            | `false`, `2`         | Indique que les portes du train n’ont pas pu s’ouvrir suite à un défaut technique.                              |
| defCdeFerPV           | DEF. CDE. FER. PV            | `false`, `2`         | Indique que les portes du train n’ont pas pu se fermer complètement / verrouillées suite à un défaut technique. |
| obstalceActive        | VARIABLE CODE                | `false`, `true`      |                                                                                                                 |
| longTrain             | TRAIN LONG                   | `false`, `true`      | Indique que le train présent est composé de 8 caisses.                                                          |
| TMSActive             | TMS                          | `false`, `true`, `2` | Indique que le train envoie bien des télémesures de synthèse (communiquant).                                    |
| EVACActive            | ÉVACUATION                   | `false`, `2`         | Indique que le train est en mode Évacuation.                                                                    |
| defTech               | DEF. TECHNIQUE               | `false`, `2`         | Indique qu’un défaut technique touche le train.                                                                 |
| defLtpa               | DEF. LTPA                    | `false`, `2`         | Indique que la liaison Train-PA n’est pas effective.                                                            |
| tneHorsZGAT           | TNE/TNI HORS ZGAT            | `false`, `2`         | Indique que le train n’emmet plus ou n’est plus équipé alors qu’il est contrôlé en ligne.                       |
| fuKSEPO               | FU K.SE.PO                   | `false`, `2`         | Indique que la cause du FU est la commutation du K.SE.PO.                                                       |
| fuSurvitesse          | FU SURVITESSE                | `false`, `2`         | Indique que le FU est dû à une survitesse contrôlée par le SAET/PA                                              |
| fuDiscMob             | FU DISC. MOBILITE            | `false`, `2`         | Indique que la cause du FU est une discordance entre la mesure de la vitesse des roues et la mesure physique.   |
| fuVacma               | FU VACMA                     | `false`, `2`         | Indique que le FU est causé par le système de veille automatique.                                               |
| fuKPAMN               | FU KPAMN                     | `false`, `2`         | Indique que le FU est dû à la commutation du K.SC.                                                              |
| fuPil                 | FU PILOTE                    | `false`, `2`         | Indique que le FU a été causé par le conducteur du train (manipulateur, KFU…)                                   |
| fuObsColl             | FU OBS/COLL                  | `false`, `2`         | Indique que le FU est dû à une collision détectée par le chasse corps.                                          |
| fuNoFS                | FU ABS. FS                   | `false`, `2`         | Indique que le FU est dû à la perte de la Fréquence Sécurité.                                                   |
| fuRuptAtt             | FU RUPT. ATTELAGE            | `false`, `2`         | Indique que le FU est dû à la rupture d’un attelage.                                                            |
| testAuto              | TEST AUTO                    | `false`, `true`      | Indique que la rame effectue ses tests FU automatiques.                                                         |
| defCvs                | DÉFAUT CVS                   | `false`, `2`         | Indique que le Convertisseur Statique est défectueux.                                                           |
| trainBattery          | TRAIN EN BATTERIE            | `false`, `2`         | Indique que le train puise son alimentation en batteries.                                                       |
| btDelest              | DELESTAGE BT                 | `false`, `2`         | Indique que le train se déleste de l’électricité et passe en mode Basse Tension.                                |
| defDistBt             | DEF. DIST. BT                | `false`, `2`         | Indique que la Basse Tension n’est plus correctement distribuée (plus de batterie).                             |
| defPart750            | DEFAUT PART. DJ 750V         | `false`, `2`         | Indique que le train ne peux pas exploiter le 750V suite à un défaut.                                           |
| abs750                | ABSENCE 750V                 | `false`, `2`         | Indique que le train ne reçoit plus de HT.                                                                      |
| defPartOuvPV          | DEF. PARTIEL OUV. PV         | `false`, `2`         | Indique qu’au moins 1 porte n’a pas plus s’ouvrir complètement.                                                 |
| defTotOuvPV           | DEF. TOTAL OUV. PV           | `false`, `2`         | Indique qu’au moins 1 porte n’a pas plus se fermer complètement.                                                |
| trainInscrit          | TRAIN INSCRIT                | `false`, `true`      | Indique que le train est à l’arrêt en ZOPP                                                                      |
| evacUitp              | ÉVACUATION UITP              | `false`, `true`      | Indique qu’une évacuation est en cours en station (le train n’a pas quitté la ZOPP et un KSA a été tiré).       |
| IOP                   | IOP                          | `false`, `true`      | Indique que le train est soumis à une Interdiction d’Ouverture Portes.                                          |
| nullSpeed             | VITESSE NULLE                | `false`, `true`      | Indique que la vitesse du train est contrôlée comme nulle par tout les équipements.                             |
| selOuvDroite          | SEL. OUV. DROITE             | `false`, `true`      | Indique que le KST est commuté sur Droite                                                                       |
| selOuvGauche          | SEL. OUV. GAUCHE             | `false`, `true`      | Indique que le KST est commuté sur Gauche                                                                       |
| blockedTrain          | RAME BLOQUÉE                 | `false`, `2`         | Indique que le train est bloqué en station.                                                                     |
| defDCA                | DÉFAUT DCA                   | `false`, `2`         | Indique que le Dispositif de Conduite Automatique est en proie à un défaut.                                     |
| cmdOuvPortesTrain     | CMD. OUV. PORTES             | `false`, `true`      | Indique que le train a commandé l’ouverture de ses portes.                                                      |
| opl                   | OUV. PORTES. LIGNE           | `false`, `2`         | Indique qu’au moins 1 porte de train est ouverte sans être inscrit.                                             |
| lvsTrain              | LIAISON VEH. STATION         | `false`, `true`, `2` | Indique la communication entre le train et la station.                                                          |
| seqDemTrain           | SÉQ. DÉMMARAGE               | `false`, `true`      | Indique que le train effectue sa séquence de démarrage automatique (sortie quai)                                |
| asmd                  | 0.8 ASMD                     | `false`, `true`      | Indique que le train est sujet à une télécommande d’Arrêt en Station Mode Dégradé à 0.8m/s                      |
| v0pas                 | P0 PAS                       | `false`, `2`         | Indique que le train freine jusqu’à l’arrêt complet sur le champ suite à une commande du PA.                    |
| cmdFu                 | COMMANDE FU                  | `false`, `2`         | Indique qu’un FU a été commandé (soit par le MR, soit Pilote, ect…)                                             |
| fsOk                  | FS VALIDE                    | `false`, `true`, `2` | Indique la réception de la Fréquence de Sécurité autorisant le train à rouler en CAI ou mode PA.                |
| fuFranch              | FU FRANCHISSEMENT            | `false`, `2`         | Indique que le train a commandé un FU suite au franchissement d’un signal.                                      |
| inhibedCycleSeq       | CYCLE/SEQ INHIB.             | `false`, `true`      | Indique que les cycles et séquences ne s’appliquent pas à ce train.                                             |
| autoIti               | ITI. AUTOMATIQUES            | `false`, `true`      | Indique que les itinéraires se positionnent automatiquement à l’approche du train.                              |
| defAppSeq             | DEF. APP. SEQ.               | `false`, `2`         | Indique que l’application de la séquence a été défectueuse.                                                     |
| activeMission         | MISSION EN COURS             | `false`, `true`      | Indique que le train est en mission.                                                                            |
| waitingMission        | ATTENTE MISSION              | `false`, `true`      | Indique que le train est en attente d’une mission.                                                              |
| defExeMission         | DEF. EXE. MISSION            | `false`, `2`         | Indique que l’exécution de la mission a rencontré un problème.                                                  |
| canceledMission       | MISSION ANNULÉE              | `false`, `2`         | Indique que la mission a été annulée.                                                                           |
| autorisedTrain        | TRAIN AUTORISE               | `false`, `2`         | Indique que le train est autorisé à pénétrer en zone occupée ou traverser un signal fermé.                      |
| fsForce               | FS FORCÉE                    | `false`, `2`         | Indique que l’absence de FS est inhibé sur ce train.                                                            |
| execAcc               | ÉXECUTION ACC.               | `false`, `2`         | Indique que le train exécute une séquence s’accostage.                                                          |
| accosting             | ACC. EN COURS                | `false`, `true`      | Indique que le train est en pleine exécution de l’accostage.                                                    |
| endAcc                | FIN MISSION ACC.             | `false`, `2`         | Indique que l’accostage est terminé, ou la mission a été annulée.                                               |
| prodPert              | PROG. PERTURBE               | `false`, `true`      | Indique que la table horaire du train n’est plus respectée suite à un train devant.                             |
| modeDegr              | MODE DEGRADÉ                 | `false`, `true`      | Indique que les tables horaires ne sont plus respectées suite à un incident.                                    |
| trainLights           | ÉCLAIRAGE                    | `false`, `true`, `2` | Indique la présence de lumière dans le compartiment passager.                                                   |
| trainHeating          | CHAUFFAGE                    | `false`, `true`, `2` | Indique la présence du chauffage dans le compartiment passager.                                                 |
| trainFans             | VENTILLATION                 | `false`, `true`, `2` | Indique la présence de ventilation dans le compartiment passager.                                               |
| trainSmoke            | FUMÉE                        | `false`, `2`         | Indique que de la fumée a été détectée dans le train.                                                           |
| trainEstinguisher     | EXTINCTEUR                   | `false`, `2`         | Indique qu’au moins 1 extincteur n’est plus contrôlé en place.                                                  |
| trainTempBrakes       | TEMP. FREINS                 | `false`, `2`         | Indique que la température des coffrets de freins est trop élevée.                                              |
| trainComp             | COMPRESSEUR                  | `false`, `true`, `2` | Indique la présence du compresseur.                                                                             |
| trainSusp             | SUSPENSIONS                  | `false`, `2`         | Indique le bon fonctionnement des supensions.                                                                   |
| trainKSA              | KSA ACTIONNÉ                 | `false`, `2`         | Indique qu’un ou plusieurs KSA ont été actionnés.                                                               |
| trainDefSupportWheels | PNEU PORTEUR                 | `false`, `2`         | Indique qu’un pneu porteur a été contrôlé en dégonflement.                                                      |
| trainDefGuideWheels   | PNEU GUIDE                   | `false`, `2`         | Indique qu’un pneu guide a été contrôlé en dégonflement.                                                        |
| trainFrott            | FROTTEURS                    | `false`, `true`, `2` | Indique l’état des frotteurs.                                                                                   |
| autoTrain             | TRAIN EN CAI                 | `false`, `true`      | Indique que le train est en Conduite Automatique Intégrale ou que le KSC a été commuté sur PA.                  |
| manuTrain             | TRAIN COMMUTE CM             | `false`, `true`      | Indique que le train est commuté en Conduite Manuelle.                                                          |
| doubleTrain           | RAME DOUBLE                  | `false`, `true`      | Indique que la rame est accouplée avec une autre.                                                               |
| trainSOS              | DÉTRESSE                     | `false`, `2` /!\ READ ONLY        | Indique l’émission d’un signal de détresse (BPNA, BPAU…)                                                        |
| trainPilot            | VÉHICULE PILOTE              | `false`, `true`      | Indique que le train est pilote de convoi double.                                                               |
| defSynthVoc           | DEF. SYNTH. VOCALE           | `false`, `2`         | Indique une discordance d’annonce sonores dans le train.                                                        |
| reguTrain             | RAME REGULÉE                 | `false`, `true`      | Indique que la rame est régulée selon la table horaire.                                                         |
| defLectBal            | DEF. LECTURE. BALISE         | `false`, `2`         | Indique que le train n’a pas correctement lu une balise de vitesse.                                             |
| defKIBS               | KIBS ACTIF                   | `false`, `2`         | Indique qu'une inhibition des portes est en cours.                                                              |
| tractionS1            | TRACTION SENS 1              | `false`, `true`      | Indique que le sens de traction est le sens 1                                                                   |
| tractionS2            | TRACTION SENS 2              | `false`, `true`      | Indique que le sens de traction est le sens 2                                                                   |
| cmdTraction           | CMD. TRACTION                | `false`, `true`      | Indique qu'une traction est commandée.                                                                          |
| activeOnduls          | ONDULEURS EN FONC.           | `false`, `true`      | Indique que les onduleurs sont en fonction.                                                                     |
| avarieOnduls          | AVARIE ONDULEUR              | `false`, `2`         | Indique l'avarie d'au moins 1 onduleur.                                                                         |
| patEnr                | PATINAGE/ENRAYAGE            | `false`, `2`         | Indique le patinage ou l'enrayage du train lors de la traction ou du freinage.                                  |
| neutralKDJ            | KDJ. NEUTRE                  | `false`, `true`      | Indique que le KDJ est sur neutre (télécommandes de vitesse possible)                                           |
| alaVigil              | VIGILANCE                    | `false`, `2`         | Indique que le conducteur n'a pas répondu aux alarmes de vigilance signaux.                                     |
| activeFU              | FU ACTIF                     | `false`, `true`      | Indique que le Freinage d'Urgence est actif.                                                                    |
| activeFI              | FI ACTIFS                    | `false`, `true`      | Indique que les Freins d'Immobilisation sont serrés.                                                            |
| defFN                 | DÉFAUT FN                    | `false`, `2`         | Indique un défaut du Freinage Normal.                                                                           |
| defFU                 | DÉFAUT FU                    | `false`, `2`         | Indique un défaut du Freinage d'Urgence.                                                                        |
| permBrake             | FREIN PERMANENT              | `false`, `true`      | Indique que le frein permanent est actionné.                                                                    |
| activeFMS             | FMS ACTIONNE                 | `false`, `true`      | Indique l'actionnement du Frein Maximal de Service.                                                             |
| vitModifTrain         | VIT. MODIFIÉE TRAIN          | `false`, `true`      | Indique que la vitesse maximale du train est modifiée par une télécommande.                                     |
| vitModifSta           | VIT. MODIFIÉE STATION        | `false`, `true`      | Indique que la vitesse maximale du train est modifiée par une commande station.                                 |
| vitModifPAS           | VIT. MODIFIÉE PAS            | `false`, `true`      | Indique que la vitesse maximale du train est modifiée par le Pilote Automatique de Section.                     |
| cmd08ms               | 0.8 M/S                      | `false`, `true`      | Indique que la télécommande active est celle de 0.8m/s.                                                         |
| waitLectBal           | ATTENTE LECTURE BALISE       | `false`, `2`         | Indique que le train attends la lecture d'une balise fixe avant de tractionner suite à une télécommande.        |
| cmd0ms                | 0 M/S                        | `false`, `true`      | Indique que la télécommande active est celle de 0m/s.                                                           |
| cmd5ms                | 5 M/S                        | `false`, `true`      | Indique que la télécommande active est celle de 5m/s.                                                           |
| defTelec              | DEF. TÉLÉCOMMANDE            | `false`, `2`         | Indique que la télécommande n'a pas été effective (pas reçue, refusée...)                                       |
| cmd10ms               | 10 M/S                       | `false`, `true`      | Indique que la télécommande active est celle de 10m/s.                                                          |
| survTelec             | SURVITESSE COMMANDE          | `false`, `2`         | Indique que la télécommande actionnée génère une survitesse par rapport à la vitesse nominale du canton.        |
| forbCommand           | COMMANDE INTERDITE           | `false`, `2`         | Indique l'impossibilité d'envoyer une télécommande de vitesse au train.                                         |
| awakeMR               | MR RÉVEILLÉ                  | `false`, `true`      | Indique que le Matériel Roulant est révéillé - il communique mais n'est pas préparé.                            |
| pretTrain             | TRAIN PRÊT                   | `false`, `true`      | Indique que le train est préparé à la conduite.                                                                 |
| defEveil              | DÉFAUT ÉVEIL                 | `false`, `2`         | Indique que l'éveil du train n'a pas été effectif (train hors SAET, sans batterie...)                           |
| deprepTrain           | DÉPRÉPARATION                | `false`, `2`         | Indique la dépréparation en cours du train.                                                                     |
| defEndorm             | DÉFAUT ENDORMISSEMENT        | `false`, `2`         | Indique que l'endormissement n'a pas été effectif (refus...)                                                    |
| defDeprep             | DÉFAUT DÉPREP.               | `false`, `2`         | Indique que la dépréparation a été impossible (préparation simuatanée...)                                       |
| echecPrep             | ÉCHEC PRÉP.                  | `false`, `2`         | Indique que la préparation du train est à l'échec (défaut détecté, incident...)                                 |
| refusDeprep           | REFUS DÉPREP                 | `false`, `2`         | Indique que la dépréparation a été refusée (train hors SAET, en ligne, train en mouvement...)                   |
| validTests            | TESTS VALIDES                | `false`, `true`      | Indique que les tests automatiques du train sont valides, le train est prêt à l'exploitation.                   |
| echecTestFU           | TEST FU A L'ECHEC            | `false`, `2`         | Indique que le test FU n'a pas été validé, le train n'est pas éligible en ligne.                                |
| activeTests           | TESTS EN COURS               | `false`, `true`      | Indique que les tests automatiques du train sont en cours.                                                      |
| unvalidTest           | TEST NON VALIDE              | `false`, `2`         | Indique que les tests automatiques ne sont pas concluants, le train n'est pas éligible.                         |
| speed                 | Vitesse                      | INT                  | La vitesse du train (dizaines par dizaines)                                                                     |
| mission               | MISSION                      | NON-UTILISE /!\ READ ONLY          | La mission actuelle du train.                                                                                   |
| cptFu                 | Compt. FU                    | INT                  | Le nombre de FU du MR.                                                                                          


### Tableau des états disponibles pour les stations:

| État                    | Nom                                | Valeurs             | Signification                                                                                                                                                                          |
|-------------------------|------------------------------------|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| doorsOpened             | PP OUVERTES                        | `false`, `true`     | Indique que les portes palières sont toutes ouvertes.                                                                                                                                  |
| doorsClosed             | PP FERMÉES                         | `false`, `true`     | Indique que toutes les portes sont fermées et verrouillées.                                                                                                                            |
| doorsOpenedPAS          | CDE. OUV. PP PAS                   | `false`, `true`     | Indique que le PAS a commandé l’ouverture des FQ.                                                                                                                                      |
| doorsClosedPAS          | CDE. FER. PP PAS                   | `false`, `true`     | Indique que le PAS a commandé la fermeture des FQ.                                                                                                                                     |
| defPartOuvPP            | DEF. PART. OUV. PP                 | `false`, `2`        | Indique qu’une ou plusieurs PP n’ont pas été contrôlées ouvertes par le quai.                                                                                                          |
| defPartFerPP            | DEF. PART. FER. PP                 | `false`, `2`        | Indique qu’une ou plusieurs PP n’ont pas été contrôlées fermées par le quai.                                                                                                           |
| defTotOuvPP             | DEF. TOT. OUV. PP                  | `false`, `2`        | Indique que l’ensemble de la FQ n’a pas été contrôlé ouverte.                                                                                                                          |
| defTotFerPP             | DEF. TOT. FER. PP                  | `false`, `2`        | Indique que l’ensemble de la FQ n’a pas été contrôlé fermée.                                                                                                                           |
| doorsOpenedWithoutTrain | PP OUV. SANS TRAIN EN ZOPP         | `false`, `2`        | Indique qu’une ou plusieurs PP ont été détectées déverrouillées alors qu’aucun train n’est inscrit au quai (à l’arrêt dans la ZOPP).                                                   |
| activeObs               | INUTILISÉ                          | NON                 |                                                                                                                                                                                        |
| doorsObstacle           | DETECTION OBSTACLE                 | `false`, `2`        | Indique que la FQ rencontre un Défaut Partiel de Fermeture car une ou plusieurs PP sont obstruées à la fermeture.                                                                      |
| condemnedDoor           | PP CONDAMNE PAR CLÉ                | `false`, `2`        | Indique qu’une ou plusieurs PP rencontre un Défaut Partiel d’Ouverture car un agent de terrain a condamné la / les PP en questions par la clé de quai.                                 |
| openedEDoors            | PS OUVERTE                         | `false`, `2`        | Indique qu’au moins une Porte de Secours est contrôlée déverrouillée.                                                                                                                  |
| lockedEDoors            | PS VEROUILLÉES                     | `false`, `true`     | Indique que toutes les Portes de Secours sont contrôlées fermées et verrouillées.                                                                                                      |
| openedPEQ               | PEQ OUVERTE                        | `false`, `2`        | Indique qu’au moins une des deux Portes d’Extrémité de Quai est contrôlée déverrouillée.                                                                                               |
| lockedPEQ               | PEQ VEROUILLÉES                    | `false`, `true`     | Indique que les deux Portes d’Extrémité de Quai sont contrôlées fermées et verrouillées.                                                                                               |
| unlockedPMS             | PMS DEVEROUILLÉ                    | `false`, `2`        | Indique que le Pupitre Manuel de Station est contrôlé déverouillé.                                                                                                                     |
| engagedPMS              | PMS ENGAGÉ                         | `false`, `2`        | Indique que le PMS est en action.                                                                                                                                                      |
| manualExpKeyEng         | CLE EXPLOITATION MANUELLE ENGAGÉE  | `false`, `2`        | Indique que le commutateur d’Exploitation Manuelle du PMS a été tourné dans l’état de contrôle manuel.                                                                                 |
| maintKeyEng             | CLE MAINTENANCE ENGAGÉE            | `false`, `2`        | Indique que le commutateur de Maintenance a été tourné dans la position de Maintenance.                                                                                                |
| manuelPPOpening         | CDE MANUELLE OUV. PP               | `false`, `2`        | Indique que le PMS a ordonné une ouverture des PP.                                                                                                                                     |
| manuelPPClosing         | CDE MANUELLE FER. PP               | `false`, `2`        | Indique que le PMS a ordonné une fermeture des PP.                                                                                                                                     |
| departAuth              | AUTOR. DÉPART                      | `false`, `true`     | Indique que l’ILADS, indiquant le bon verrouillage de la FQ, est actif, mais aussi que toutes les conditions de sécurités (PV fermées, aucun défaut ou d’ordre d’arrêt…) sont réunies. |
| departForce             | FORCAGE DÉPART                     | `false`, `2`        | Indique que le PMS ordonne le forcage du départ d’un train.                                                                                                                            |
| HLP                     | HLP                                | `false`, `true`     | Indique que le quai est soumis à un Haut Le Pied, c’est-à-dire que le train passera la station sans s’arrêter complètement.                                                            |
| DSO                     | DSO/IDPO                           | `false`, `true`     | Indique la présence d’un blocage par Départ Sur Ordre ou Interdiction de Départ Portes Ouvertes.                                                                                       |
| SSO                     | SSO                                | `false`, `true`     | Indique la présence d’un Service Sur Ordre, sous entendu qu’un ou plusieurs signaux sont défectueux.                                                                                   |
| status                  | INTERNE AU CODE                    | NON                 |                                                                                                                                                                                        |
| IDPOAlreadyActiveByPLTP | IDPO ACTIF PAR PLTP                | `false`, `true`     | Indique que le blocage à quai est commandé par commutation du commutateur d’IDPO / DSO tout PAS sur le PLTP                                                                            |
| PLTPIDPOInhibed         | INUTILISÉ                          | NON                 |                                                                                                                                                                                        |
| IDPOAlreadyActiveByALC  | IDPO ACTIF PAR ALC/SECU AUTO       | `false`, `true`     | Indique que le blocage à quai est commandé par l’Alarme Logique de Canton (anti-entassement, anti-collision…) ou par un arrêt de sécurité automatique (alarme majeure).                |
| ALCIDPOInhibed          | INUTILISÉ                          | NON                 |                                                                                                                                                                                        |
| alimDef                 | DÉFAUT ALIMENTATION                | `false`, `2`        | Indique que la station n’est pas correctement alimentée. Des équipements sont contrôlés hors tension.                                                                                  |
| actualTime              | TEMPS D’ARRÊT EN STATION           | INT – LECTURE SEULE | Permet de lire le temps d’échange voyageur avant le départ automatique du véhicule. Au delà, le train commencera sa séquence de départ.                                                |
| afdActive               | AUTORISATION FORCAGE DÉPART        | `false`, `true`     | Indique une commande de forcage départ (en addition avec la commande PCC et le bouton du PMS).                                                                                         |
| cancelAfd               | ANNULATION OPÉRATION               | `false`, `2`        | Indique que l’opération a été annulée (bouton du PMS relaché…)                                                                                                                         |
| VVTS1                   | LIM. VIT. VENTS TRAVAUX SENS 1     | `false`, `true`     | Indique qu’une limite de vitesse est présente sur le sens 1, à hauteur de 30km/h max.                                                                                                  |
| vvtS1AlreadyOn          | VITESSE PRÉSENTE PAR PAS           | `false`, `true`     | Indique que le PAS modifie déjà la vitesse de la zone.                                                                                                                                 |
| VVTS2                   | LIM. VIT. VENTS TRAVAUX SENS 2     | `false`, `true`     | Indique qu’une limite de vitesse est présente sur le sens 2, à hauteur de 30km/h max.                                                                                                  |
| vvtS2AlreadyOn          | VITESSE PRÉSENTE PAR PAS           | `false`, `true`     | Indique que le PAS modifie déjà la vitesse de la zone.                                                                                                                                 |
| depaActive              | DÉPART IMMEDIAT                    | `false`, `true`     | Indique qu’un ordre de départ immédiat est en cours.                                                                                                                                   |
| defDepa                 | DÉFAUT DÉPART                      | `false`, `2`        | Indique que l’ordre de départ n’a pas pu être effectif (appel phonie, évac…)                                                                                                           |
| idpfActive              | INTER. DÉPART PORTES FERMEES       | `false`, `true`     | Indique qu’une interdiction de départ portes fermées est en cours.                                                                                                                     |
| impIdpf                 | IDPF IMPOSSIBLE                    | `false`, `2`        | Indique que l’IDPF n’a pas été effective suite à un forcage départ ou un DEPA.                                                                                                         |
| istaActive              | INTER. ARRÊT STATION               | `false`, `true`     | Indique qu’une interdiction de stationnement est en cours.                                                                                                                             |
| istaBlock               | BLOCAGE AUTO PAR ALC/UCA           | `false`, `2`        | Indique que l’ISTA n’a pas été respectée suite à une ALC, une UCA, une perte FS ou autre.                                                                                              |
| mapfActive              | MAINT. ARRÊT PORTES FERMÉES        | `false`, `true`     | Indique qu’un maintien à l’arrêt portes fermées est en cours.                                                                                                                          |
| mapfImp                 | MAPF IMPOSSIBLE                    | `false`, `2`        | Indique l’impossibilité du MAPF suite à un ordre suppérieur ou un échange voyageur déjà en cours                                                                                       |
| defOrderExec            | DÉFAUT EXECUTION ORDRE             | `false`, `2`        | Indique qu’un ordre n’a pas pu être exécuté pour certaines raisons qui sont souvent indiquées par les voyants adjacents.                                                               |
| selAcc                  | LECTURE SEULE                      | `false`, `2`        | Indique que le canton est sujet à un accostage.                                                                                                                                        |
| pzo                     | LECTURE SEULE                      | `false`, `2`        | Indique une pénétration en zone occupée.                                                                                                                                               |
| tcs                     | LECTURE SEULE                      | `false`, `2`        | Indique un défaut dans la télécommande sécurisée.                                                                                                                                      |
| ldi                     | LECTURE SEULE                      | `false`, `2`        | Indique un problème dans la logique d’itinéraire.                                                                                                                                      |
| pdp                     | LECTURE SEULE                      | `false`, `2`        | Indique la perte de détection positive d’un train.                                                                                                                                     |
| coupFs                  | LECTURE SEULE                      | `false`, `2`        | Indique que le canton ne reçois plus de FS.                                                                                                                                            

* ## triggerSpecialAction
<br>

**Cette fonction permet de déclancher un événement sur un élement.**
<br>
Cette fonction admet comme arguments: 
<br>

* L'élement soumis au changement (train ou station) => _string_
* L'identifiant (train) / le nom (station) de l'élement sujet au changement => _string_
* L'évennement à déclancher => _string_
* Les arguments de déclanchement de la fonction (se référer à la table ci-dessous) => _object_

| Événement    | Élement | Arguments |
| -------- | ------- | ------- |
| emCall  | train    | caller: `UCA` ou `PILOT`|

> Exemple:
<br>

```js
pcc.triggerSpecialAction('train', '2', 'emCall', { caller: 'UCA' }) //Déclancher un appel de détresse sur le train 2, envoyé par le Matériel Roulant (ou Unité de Contrôle des Alarmes)
```

* ## manageTrains
<br>

**Cette fonction permet de gérer la création, la destruction et la modification de trains**
<br>
Cette fonction admet comme arguments: 
<br>

* L'opération à effectuer sur l'élement (spawn ou remove) => _string_
* L'identifiant de l'élement sujet au changement => _string_
* Les arguments de déclanchement de la fonction (se référer à la table ci-dessous) => _object_

| Opération    | Arguments |
| -------- | ------- |
| spawn  | initial: `set` ou `unset`; owner: _string_; type: _string_; |
| remove  |  |

> Exemple:
<br>

```js
pcc.manageTrains('spawn', '19', { initial: 'set', owner: 'Amaury', type: 'MP14' }) //Faire spawn un train d'ID 19 obtenu par Amaury, déjà préparé et de matériel MP14.
pcc.manageTrains('remove', '19') //Faire disparaitre un train d'ID 19
```