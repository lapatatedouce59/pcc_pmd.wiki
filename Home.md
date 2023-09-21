# Bienvenue dans la documentation du PCC!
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
pcc.changeElementState('train', '2', 'emCall', { caller: 'UCA' }) //Déclancher un appel de détresse sur le train 2, envoyé par le Matériel Roulant (ou Unité de Contrôle des Alarmes)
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

| Événement    | Arguments |
| -------- | ------- |
| spawn  | initial: `set` ou `unset`; owner: _string_; type: _string_; |
| remove  |  |

> Exemple:
<br>

```js
pcc.manageTrains('spawn', '19', { initial: 'set', owner: 'Amaury', type: 'MP14' }) //Faire spawn un train d'ID 19 obtenu par Amaury, déjà préparé et de matériel MP14.
pcc.manageTrains('remove', '19') //Faire disparaitre un train d'ID 19
```