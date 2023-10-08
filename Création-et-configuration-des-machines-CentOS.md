# Création de machines CentOS
## Prérequis
Avant de passer à la création de vos machines vous allez devoir importer l'iso CentOs dans l'ESXi. Pour ce faire : 
- Rendez vous dans l'onglet "Stockage"
- Cliquez sur "Nouvelle banque de données"
- Cliquer sur "Suivant" en sélectionnant bien "Créer une base de données VMFS"
- Choisissez le nom (datastore2) et choisissez le périphérique disposant de l'espace (le deuxième disque créé lors de la configuration de ESXi) puis cliquez sur suivant.
- Sélectionner l'option de partitionnement qui vous correspond et créez le disque dur virtuel.
- Rendez vous sur le disque dur en clique sur le nom précédemment choisi puis "Explorateur de banque de données", "Créer un répertoire" (iso) puis rendez vous dans ce répertoire et cliquez sur "Télécharger" et sélectionner l'iso CentOs.

## Installation et configuration globale

- Rendez vous dans l'onglet "Machine Virtuelles"
- Cliquez sur "Créez/Enregistrer une machine virtuelle"
- Cliquez sur "Suivant"
- Spécifiez le nom (centos-client, centos-server, centos-bridge)
- Pour "Compatibilité", sélectionnez "Machine Virtuelle ESXi 7.0 U2"
- Pour "Famille de système d'exploitation invité", sélectionnez "Linux"
- Pour "Version du SE invité", sélectionnez "CentOS 7 (64 bits)"
- Sélectionnez le stockage précédemment créer (datastore2)
- Allez dans l'option "Lecteur de CD/DVD 1" et choisissez l'option "Fichier ISO banque de données" et renseignez l'iso précédemment mis dans le répertoir "iso" dans le datastore2
- Créez la machine et démarrez la pour la configurer



## Configuration pour la machine "client"
### Configuration IP
```
sudo nmtui
```
- Sélectionner l'ens192 et éditez la configuration
- Retirez ce qui se trouve dans périphérique.
- Configuration IPV4 en manuelle
- Ajoutez l'adresse ip de votre client suivi de son masque (par ex.: 192.168.20.2/24)
- Ajoutez sa passerelle (par ex.: 192.168.20.1)
- Cochez connecter automatiquement en bas de la fenêtre
- Sauvegardez
- Pour mettre a jour les addresses ip il faut faire ces commandes : 
```
sudo systemctl stop NetworkManager
sudo systemctl disable NetworkManager
sudo systemctl restart network
ip addr
sudo systemctl enable NetworkManager
sudo systemctl start NetworkManager
```
## Configuration pour la machine "serveur"
### Configuration IP
```
sudo nmtui
```
- Sélectionner l'ens192 et éditez la configuration
- Retirez ce qui se trouve dans périphérique.
- Configuration IPV4 en manuelle
- Ajoutez l'adresse ip de votre client suivi de son masque (par ex.: 192.168.10.2/24)
- Ajoutez sa passerelle (par ex.: 192.168.10.1)
- Sauvegardez
- Cochez connecter automatiquement en bas de la fenêtre
- Pour mettre a jour les addresses ip il faut faire ces commandes : 
```
sudo systemctl stop NetworkManager
sudo systemctl disable NetworkManager
sudo systemctl restart network
ip addr
sudo systemctl enable NetworkManager
sudo systemctl start NetworkManager
```
### Configuration serveur WEB
Pour créer le serveur web, on va utiliser Apache.
On va donc l'installer 
```
yum install httpd
```
### Configuration firewall
ATTENTION: Il ne faut pas oublier d'ouvrir le port 80 du serveur web (fermé de base à cause du firewall):
```
firewall-cmd --zone=public --add-port=80/tcp --permanent
```


## Configuration pour la machine "bridge"
### Configuration IP
```
sudo nmtui
```
- Sélectionner l'ens192 et éditez la configuration
- Retirez ce qui se trouve dans périphérique.
- Configuration IPV4 en manuelle
- Ajoutez l'adresse ip de votre passerelle de la VLAN_CLIENT suivi de son masque (par ex.: 192.168.20.1/24)
- Ajoutez l'adresse ip de votre passerelle de la VLAN_SERVER suivi de son masque (par ex.: 192.168.10.1/24)
- Ajoutez sa passerelle (par ex.: 192.168.1.1)
- Cochez connecter automatiquement en bas de la fenêtre
- Sauvegardez
### Activation du routage
Tout d'abord, on met les commandes suivantes pour pouvoir activer le routage sur la machine:
```
net.ipv4.ip_forward = 1 dans le fichier se trouvant "/etc/sysctl.conf"
sysctl -p /etc/sysctl.conf
service network restart
```
Une fois arrivé ici, le routage est actif, ce qui veut dire que la machine peut fonctionner "comme un routeur".
