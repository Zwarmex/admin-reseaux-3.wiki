Bienvenue sur le wiki !
Ici vous allez apprendre à créer, configurer et utiliser l'hyperviseur ESXi sur VMWare Workstation.
Après avoir lu ce wiki vous serez capable de : 
- [Installer l'hyperviseur vmware ESXi sur votre machine locale](https://github.com/Zwarmex/admin-reseaux-3/wiki/Installation-et-configuration-ESXi)
- [Installer sur cet hyperviseur trois VMs centos 7](https://github.com/Zwarmex/admin-reseaux-3/wiki/Cr%C3%A9ation-et-configuration-des-machines-CentOS)
  - La première puisse servir de client
  - La seconde puisse servir de serveur web
  - La troisème qui servira de router entre les ports groupes des deux machines précédentes
- [Configurez le vswitch de votre hyperviseur afin d’avoir trois ports groups (VLANs)](https://github.com/Zwarmex/admin-reseaux-3/wiki/Création-des-différents-VLANS)
  - Le premier où se trouvera la machine "client" (VLAN_CLIENT)
  - Le deuxième où se trouvera la machine "serveur" (VLAN_SERVEUR)
  - Le troisième où se trouvera la machine "bridge" qui fera le lien entre les deux ports groupe précédemment cités (VLAN_BRIDGE)

***


_Ecrit par Julien Pollart et Samuel Lambert_