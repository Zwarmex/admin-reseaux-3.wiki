Bienvenue sur le wiki !
Ici vous allez apprendre à créer, configurer et utiliser l'hyperviseur ESXi sur VMWare Workstation.
Après avoir lu ce wiki vous serez capable de : 
- Installer un hyperviseur vmware ESXi sur votre machine locale 
- Installer sur cet hyperviseur trois VMs centos 7 (ou autre). 
  - La première puisse servir de client
  - La seconde puisse servir de serveur web
  - La troisème qui servira de router entre les ports groupes des deux machines précédentes
- Configurez le vswitch de votre hyperviseur afin d’avoir trois ports groups (VLANs)
  - Le premier où se trouvera la machine "client" (VLAN_CLIENT)
  - Le deuxième où se trouvera la machine "serveur" (VLAN_SERVEUR)
  - Le troisième où se trouvera la machine "bridge" qui fera le lien entre les deux ports groupe précédemment cités (VLAN_BRIDGE)

Voici la table des matières (que vous pouvez aussi retrouver sur la droite de votre écran)


***


Tables des matières : 
- [Prérequis pour la configuration du serveur ESXi](https://github.com/Zwarmex/admin-reseaux-3/wiki/Prérequis-pour-la-configuration-du-serveur-ESXi)
  - [Prérequis](https://github.com/Zwarmex/admin-reseaux-3/wiki/Prérequis-pour-la-configuration-du-serveur-ESXi#prérequis)
- [Installation et configuration ESXi](https://github.com/Zwarmex/admin-reseaux-3/wiki/Installation-et-configuration-ESXi)
  - [Création de la machine virtuelle avec l'iso ESXi](https://github.com/Zwarmex/admin-reseaux-3/wiki/Installation-et-configuration-ESXi#cr%C3%A9ation-de-la-machine-virtuelle-avec-liso-esxi)
  - [Configuration de la machine ESXi](https://github.com/Zwarmex/admin-reseaux-3/wiki/Installation-et-configuration-ESXi#configuration-de-la-machine-esxi)
- [Création et configuration des machines CentOS](https://github.com/Zwarmex/admin-reseaux-3/wiki/Création-et-configuration-des-machines-CentOS)
- [Création des différents VLANS](https://github.com/Zwarmex/admin-reseaux-3/wiki/Création-des-différents-VLANS)
