##  Introduction
Dans ce travail pratique, nous allons poursuivre la mise en place de notre infrastructure de base en configurant un cluster Proxmox à haute disponibilité. Cela consistera à interconnecter nos deux serveurs Proxmox afin qu’ils fonctionnent comme un seul système, tout en mettant en place un stockage partagé pour activer des fonctionnalités avancées, telles que la migration à chaud des machines virtuelles.

##  Architecture du Labo  
### Topologie réseau  

Nous avons établi un aperçu du schéma final de notre infrastructure après la migration, afin d'obtenir une vision générale de l'architecture.  

- Schéma des réseaux (Management, SAN, Migration, VM Network)    

![image](https://github.com/user-attachments/assets/b6a51a4c-7fd7-4c26-abf4-ee7e2515bd5b)


##  Configuration Préalable
  Tout d'abord, il faut installer Proxmox sur le deuxième hyperviseur en suivant la procédure réalisée au Lab 1.  
   Vous pouvez consulter cette procédure en cliquant sur ce lien : [[Installation de Proxmox]]
### Prérequis
- Installation du second Proxmox   

![image](https://github.com/user-attachments/assets/9319bf0f-6bf7-466e-b297-9378a6edf132)


##  Déploiement de la deuxième machine virtuelle

### **Contexte**
Afin de valider ultérieurement la fonctionnalité de migration au sein du cluster, il est nécessaire de déployer une seconde machine virtuelle.

### **Procédure**
1. **Connexion à l'hyperviseur**  
   Nous nous connectons à notre premier hyperviseur `hyps2201` via l'interface web Proxmox.

2. **Création de la VM**  
   Nous créons une nouvelle machine virtuelle basée sur Debian, en suivant la même méthodologie que précédemment.

3. **Référence**  
   Le processus de création détaillé est identique à celui documenté dans notre [procédure de déploiement VM](https://github.com/zawil-10/Administration-Reseaux-3T-/wiki/Rapport-Lab-1).  

![image](https://github.com/user-attachments/assets/9c821b04-57e7-4dc2-918b-097d0d666673)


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
  
Depuis notre serveur de rebond, nous établissons une connexion sécurisée aux interfaces web de nos deux nœuds Proxmox :  
- **Nœud 1** : `https://172.31.80.4:8006`  
- **Nœud 2** : `https://172.31.80.104:8006`  

### **Configuration des ponts réseau**  
Après authentification, nous procédons à la création de trois nouveaux ponts Linux sur chaque nœud pour segmenter le trafic réseau.  

#### Bridge SAN
- **Nom** : `san`
- **IP** : `10.250.0.4/24` (hyp01), `10.250.0.104/24` (hyp02)
- **Interface** : ens21
- **MTU** : 9000 ()

#### Bridge Migration  
- **Nom** : `migration`
- **IP** : `10.250.1.4/24` (hyp01), `10.250.1.104/24` (hyp02)
- **Interface** : ens20
- **MTU** : 1500

#### Bridge VMNet
- **Nom** : `vmNet`
- **Interface** : ens19
- **VLAN** : Activé
- **IP** : Aucune

![image](https://github.com/user-attachments/assets/66161f05-0346-499c-8f72-6d92d32efc13)

##  Création du Cluster

### Étape 1 - Création du cluster  

Maintenant que la configuration réseau est finalisée sur les deux nœuds, nous pouvons procéder à la création formelle du cluster. Cette opération s'effectue en deux phases : l'initialisation sur le nœud principal, puis l'ajout du nœud secondaire.

### **Procédure de création du cluster**

#### **1. Initialisation du cluster sur hyps0401 (nœud principal)**
Nous nous connectons à l'hyperviseur `hyps0401` qui héberge déjà nos machines virtuelles de test.

**Étapes à suivre :**
1. Naviguer vers **Datacenter** → **Cluster**
2. Cliquer sur **Créer un cluster**
3. Saisir les paramètres suivants :
   - **Nom du cluster** : `cluster-04` (en référence à notre GID 04)
   - **Réseau du cluster** : Sélectionner le pont dédié à la migration  

![image](https://github.com/user-attachments/assets/d3f11652-fd65-49ee-ada7-987a481217e4)

### Étape 2 - Jointure au cluster
- Récupération des informations de jointure     

1. **Accéder au nœud hyps0401**  
   Se connecter à l'interface d'administration du nœud `hyps0401`.

2. **Copier les informations de jointure**    
   Naviguer dans la section cluster et copier les informations d'adhésion générées par le système. 

![image](https://github.com/user-attachments/assets/198893ce-8e8e-40a8-b21f-2ced068f5368)

- Processus de jointure du second nœud    

1. **Accéder au nœud secondaire**
   - Se connecter à l'interface de `hyps0402`
   - Naviguer vers **Datacenter** → **Cluster**

2. **Coller les informations de jointure**
   - Dans la section d'adhésion au cluster
   - Coller les informations copiées depuis `hyps0401`

3. **Valider la jointure**
   - Confirmer l'opération
   - Attendre la synchronisation automatique

![image](https://github.com/user-attachments/assets/93d3e121-2154-47e7-a47f-1f4cd31506f1)   

- Vérification du statut du cluster  

![image](https://github.com/user-attachments/assets/87855e8f-e718-4278-84b5-83a65be8bb31)


##  Configuration du SAN

### Configuration iSCSI
- Paramètres du portal iSCSI
- Sélection du target
- Configuration des nœuds  

![image](https://github.com/user-attachments/assets/a81ce90f-0610-4b51-8dd7-683bb16a357a)


### Création LVM partagé
- Sélection du stockage iSCSI
- Configuration des volumes
- Options de partage   
 
![image](https://github.com/user-attachments/assets/f88d0084-9577-4a8e-bf54-d8e57358dc2b)

  
##  Validation et Tests

### Tests de connectivité
- Ping entre machines virtuelles
- Vérification avant migration

### Migration de VM   
![image](https://github.com/user-attachments/assets/fd865184-c95a-4620-aee3-cb74cf62d661)

- Processus de migration
- Sélection du stockage LVM
- Tests post-migration