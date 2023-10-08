# Création des VLANs

- Rendez vous dans l'onglet "Mise en réseau" et cliquer sur "Ajouter un groupe de ports"
- Chosissez le nom de votre VLAN (VLAN_SERVER, VLAN_CLIENT, VLAN_BRIDGE) et choisissez l'id du VLAN (dans l'ordre 1, 2, 3)

# Attribution des VLANs aux différentes machines

Pour ce faire : 
- Rendez vous dans les paramètres des différentes machines 
  - (Machines Virtuelles > {nom_de_la_machine} > Modifier > Adaptateur Réseau 1 > {nom_vlan_correspondant})