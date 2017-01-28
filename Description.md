### DuinoMultiRemote

Est un plugin de démonstration permettant à **S.A.R.A.H** d'interagir avec une carte **Arduino** afin d'en commander les "objets" ou composants pouvant y êtres sont connectés.

Toutefois, dans la plupart des montages, les retours d'états de l'arduino ne sont pas en temps-réel et il faut donc envoyer régulièrement des requêtes - en les planifiant éventuellement avec des ``CRON's`` ou des ``Timers`` - 
pour en déterminer les valeurs.

#### Le but de ce module étant de valider:

* La communication temps-réel avec ``S.A.R.A.H``
* Le rafraîchissement de portlet.

#### En agissant interactivement depuis:

* Le portlet.
  * Envoi des commandes depuis l'écran du client **S.A.R.A.H**
  * Retour d'action.

* Les objets/composants reliés à l'**Arduino:**

  * Bouton poussoir.
  * Potentiomètre.

* Des requêtes ``HTTP``

  * Sur le port 8080 en ``REST``
  * Sur le port 8888 en utilisant la commande ``emulate``.

* La commande vocale intégrée à **S.A.R.A.H**

#### Afin de commander:

  * Une LED
    * Fonction ON/OFF
    * Variation (dimming).

  * Une LED RGB.
    * Fonction ON/OFF
    * Sélection des couleurs via ``colopicker`` intégré au portlet.

  * Un display LCD
    * Etat général (ON/OFF).
    * Valeur du dimming de la LED.
    * Valeurs des composantes RGB.
    * Etat des LED's

> La plupart des montages à base d'Arduino, sont réalisés dans un but pédagogique.
Ce plugin relève de cette même volontée et devrait vous permettre de mesurer les possibilités d'interaction entre l'**Arduino** et **S.A.R.A.H**.
Tout en s'adaptant - facilement - à vos besoins spécifiques d'IOT/Domotique et de leur traitement en temps-réel.

###### [_retour_](#home)
