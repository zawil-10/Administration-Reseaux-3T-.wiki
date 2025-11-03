##  Introduction
- Objectifs du laboratoire
- Concepts clés (Cluster, SAN, Stockage partagé)

##  Architecture du Labo
### Topologie réseau
- Schéma des réseaux (Management, SAN, Migration, VM Network)
- Adressage IP des hyperviseurs

### Matériel et VM utilisés
- Liste des hyperviseurs Proxmox
- Machines virtuelles déployées

##  Configuration Préalable

### Prérequis
- Installation du second Proxmox
- Configuration des dépôts
- Vérification de l'accès aux interfaces

### Préparation Réseau
#### Tableau des interfaces réseau
| Hyperviseur | Interface | MAC | Nom Linux | Bridge associé |
|-------------|-----------|-----|-----------|----------------|
| Hyp0401 | vmbr0 | ... | ... | ... |
|         | vmnets | ... | ... | ... |
|         | vmnets.40 | ... | ... | ... |



| Hyperviseur | Interface | MAC | Nom Linux | Bridge associé |
|-------------|-----------|-----|-----------|----------------|
| Hyp0402 |vmbr0 | ... | ... | ... |   

#### Configuration des bridges
- Bridge `san` (MTU 9000)
- Bridge `migration` 
- Bridge `vmNet` (VLAN activé)

##  Création du Cluster

### Étape 1 - Création du cluster
- Nom du cluster : `cluster-GID`
- Configuration réseau de migration
- Capture d'écran de la création

### Étape 2 - Jointure au cluster
- Récupération des informations de jointure
- Processus de jointure du second nœud
- Vérification du statut du cluster

##  Configuration du SAN

### Configuration iSCSI
- Paramètres du portal iSCSI
- Sélection du target
- Configuration des nœuds

### Création LVM partagé
- Sélection du stockage iSCSI
- Configuration des volumes
- Options de partage   
 
<img width="1600" height="703" alt="image" src="https://github.com/user-attachments/assets/f88d0084-9577-4a8e-bf54-d8e57358dc2b" />

  
##  Validation et Tests

### Tests de connectivité
- Ping entre machines virtuelles
- Vérification avant migration

### Migration de VM
- Processus de migration
- Sélection du stockage LVM
- Tests post-migration