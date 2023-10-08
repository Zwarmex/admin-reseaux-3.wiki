# Création de la machine virtuelle avec l'iso ESXi
Ouvrez VMWare Workstation.
Créez une nouvelle machine virtuelle. 
Mettez l'iso ESXi précédemment téléchargé quand cela vous est demandé.
Allouez 142GB pour le disque dur. Mettez le type SCSI.
Créez un second disque dur de 80GB aussi de type SCSI.
Validez et lancez la machine virtuelle.

# Configuration de la machine ESXi

* Acceptez et paramétrez la machine (création du mot de passe root, langue du système, etc)
* La machine va surement se redémarrer plusieurs fois, _pas de panique_ ne touchez à rien et attendez.

* Une fois l'installation terminée, avant de vous rendre dans le navigateur web, il nous reste quelques changements à effectuer. 
* Lorsque vous verrez l'écran d'accueil de la machine appuyez sur "F2", il vous sera alors demandé de renseigner votre mot de passe root.
* Rendez vous alors dans le sous menu nommé "configure Management Network" à l'aide des flèches et pressez "Enter".

* Rendez vous alors dans le sous menu "IPv4 Configuraion" et selectionnez "Use dynamic IPv4 address and network configuration à l'aide de la touche "Space" puis "Enter". Vous pouvez ensuite aller désactiver IPv6.

* Ensuite lorsque tout est fini, vous allez ressortir pour retrouver tous les paramètres en appuyant sur "Escape" et vous allez redémarrer le réseau "Restart Management Network".

Vous pouvez dès maintenant vous connectez à l'interface de votre hyperviseur via votre navigateur web et l'adresse IP de votre machine ESXi (notée à l'écran).
Pour accéder à votre hyperviseur vous allez devoir vous connecter (user = root + votre mot de passe précédemment créé)

