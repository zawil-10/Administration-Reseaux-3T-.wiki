# Labo Active Directory   

## Avant propos
Active Directory (abrégé AD) est une base de données centralisée qui regroupe les informations relatives aux utilisateurs et aux ressources d'un réseau Windows, telles que les ordinateurs, les partages et les imprimantes. Élément central de l’infrastructure réseau Windows, il facilite la gestion des accès aux ressources (sécurité) et leur localisation.  

Dans le cadre de ce laboratoire, nous allons créer 2 VMs:
* Une VM qui nous servira de Windows Server
* Une VM qui nous servira de client (Windows)

La Machine Windows Server accueillera:
*  Active Directory
* Domain Service
* DNS
* DHCP
* File Sharing

## Etape 1
Nous allons commencer par supprimer l'espace de stockage ZFS précédemment créé sur les disques locaux de nos deux hyperviseurs. Celui-ci sera remplacé par un nouvel espace de stockage de type Directory, conçu pour accueillir les fichiers ISO des machines virtuelles Windows Server 2022, qui sont particulièrement volumineux.  

Nous devons aller sur l'un de nos hyperviseur, et selectionner ZFS puis cliquez sur notre disque et appuyez sur "More" en haut à droite. Appuyez sur "Destroy" pour supprimer ce disque.    

---

Une fenêtre va alors s'ouvrir pour vous demander de confirmer la suppression, pour se faire insérez le nom de votre volume et appuyez sur le bouton "Remove".  

![image](https://github.com/user-attachments/assets/58d6a9c8-dc11-4e85-8794-1549ca2cc493)

Comme pour le ZFS de votre Datacenter, il faudra aussi le supprimer au niveau de vos hyperviseur. Vous pouvez donc refaire la même manipulation qu'au-dessus mais sur **hyp-stu-GID** voici un screenshot pour vous aider.   

## Etape 2
Nous allons remplacer le ZFS en créant deux espaces de stockage de type Directory.

Le premier sera créé sur notre hyperviseur "hyp-stu-0401". Pour cela, nous accédons à l'onglet "Disks", puis au sous-onglet "Directory". Nous cliquons sur le bouton "Create: Directory", puis sélectionnez le premier disque disponible comme emplacement de stockage et n'oubliez pas de le nommer.

---

Le deuxième cluster va être directement créé sur le "Datacenter" puis dirigez-vous dans "Storage et cliquez sur le bouton "Add", selectionnez ensuite "Directory".  

Nous allons dans un premier temps, selectionner dans "Node" l'hyperviseur où nous allons installer notre windows server afin qu'il puisse accéder à cet espace de stockage et choisissez "ISO image" pour le "Content" car cet espace servira à stocker les images ISO des machines virtuelles. N'oubliez pas de le nommer. Vous pouvez ensuite appuyer sur "Add"

### Remarque 
Vous pouvez selectionner nos 2 hyperviseur lors du choix du "Node" pour que les deux hyp aient accès à l'espace de stockage.

## Etape 2
Nous allons ensuite télécharger une ISO **Windows Server** ainsi que son **virtio**. Pour cela, dirigez-vous dans le disque que nous venons de creer sous notre hyperviseur. Dans l'onglet "ISO Images", nous cliquons sur le bouton "Download from URL".
  


Pour créer les machines virtuelles Windows Server , nous aurons besoin de télécharger deux ISO :
1. L'image de Windows Server : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US.
2. L'image virtio contenant les drivers nécessaires pour Windows : https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso.  

---
Une fenêtre va s'ouvrir où vous pouvez renseigner l'url d'installation de votre ISO, vous pouvez ensuite appuyer sur "Query Url" ce qui va compléter automatiquement les autres informations. Appuyez ensuite sur "Download".


Faites cela pour les deux liens ci-dessus.

## Etape 3
Nous devons maintenant créer notre VM (machine virtuel) qui va nous servir de Windows server. Dirigez-vous vers cette procédure pour réaliser cela : [Création d'un Windows Server](https://github.com/zawil-10/Administration-Reseaux-3T-/wiki/Cr%C3%A9ation-d'une-machine-virtuelle-Windows)

## Etape 4
Maintenant que notre VM est installe, Lancez-la et suivez cette procédure pour réaliser la configuration de votre "Windows Server" : [Procédure d'installation de notre Windows Server](https://github.com/zawil-10/Administration-Reseaux-3T-/wiki/Installation-de-Windows-Server)

## 2.2. Connexion au compte administrateur

### Étape de connexion initiale
Une fois la machine virtuelle démarrée, l'écran de connexion Windows Server apparaît.

**Actions à effectuer :**
- Sélectionner l'utilisateur **Administrator**
- Saisir le mot de passe défini lors de l'installation
- Cliquer sur "Se connecter"   

![image](https://github.com/user-attachments/assets/ff6f5507-81e9-45bb-80e9-ec40a107526a)

## 3. Configuration de base des machines virtuelles

### 3.1. Configuration commune
Les opérations suivantes doivent être réalisées sur **les deux machines** (serveur et client) :

### 3.2. Premier démarrage
Au lancement de la machine virtuelle, l'application **Server Manager** s'ouvre automatiquement. Cette interface centrale permet de gérer :

-  Renommage de la machine
-  Attribution d'adresse IP
-  Changement du fuseau horaire (Time zone)
-  Gestion de l'Active Directory
-  Configuration des rôles et fonctionnalités

### 3.3. Problème détecté : Cartes réseau manquantes
**Observation importante** : Aucune option n'est disponible pour attribuer une adresse IP à la machine.

**Cause identifiée** : 
- Aucune carte réseau n'est installée
- Les drivers réseau VirtIO sont manquants
- La carte réseau VirtIO n'est pas reconnue par Windows

![image](https://github.com/user-attachments/assets/af2bc702-6916-484b-ab59-93825ca369ff)
  

![image](https://github.com/user-attachments/assets/e54724a6-0767-47dd-a1cc-541328055d4c)


### 3.4. Résolution requise
Il est nécessaire d'installer les **drivers VirtIO** avant de pouvoir configurer le réseau.   

![image](https://github.com/user-attachments/assets/e00d0cf9-cb07-41e4-9838-be4ea16deec6)  

## 3.2. Attribution d'une adresse IP

### Procédure de configuration réseau

Pour attribuer une adresse IP statique à la machine :

1. **Accéder aux paramètres réseau** :
   - Dans le **Server Manager**, localiser le paramètre **"Ethernet"**
   - Cliquer sur le **texte bleu** situé à droite de ce paramètre  

![image](https://github.com/user-attachments/assets/9667d51d-2d65-48b6-9425-f0a32d4010a8)


2. **Ouvrir la gestion des connexions** :
   - Cette action ouvre l'onglet **"Network Connections"**
   - Cet interface regroupe l'ensemble des interfaces réseau disponibles

3. **Sélection de l'interface** :
   - Identifier l'interface **"Ethernet"** dans la liste
   - Effectuer un **clic droit** sur cette interface
   - Sélectionner **"Properties"** dans le menu contextuel   

![image](https://github.com/user-attachments/assets/ae5dfaad-828d-4ed9-b6c7-a063e6ec3196)  

Nous choisissons l'option "Use the following IP address" et nous pouvons maintenant attribuer une adresse IP statique à notre machine. Nous remplissons également le masque de sous-réseau, la passerelle par défaut, ainsi que le serveur DNS.  

![image](https://github.com/user-attachments/assets/3e7c2a08-95a3-4156-ad30-f6566c049452)

## 3.3. Changement du nom de la machine virtuelle

### Contexte
La machine virtuelle a reçu un nom automatique lors de son déploiement. Pour une meilleure identification dans l'infrastructure, nous personnalisons ce nom.

### Procédure de renommage

1. **Accéder aux propriétés système** :
   - Dans le **Server Manager**, localiser le paramètre **"Computer name"**
   - Cliquer sur le **texte bleu** à droite de ce paramètre

2. **Modifier le nom** :
   - Dans la fenêtre **"System Properties"**, cliquer sur le bouton **"Change..."**
   - Saisir le **nouveau nom** souhaité dans le champ "Computer name"

3. **Validation des modifications** :
   - Cliquer sur **"Apply"** pour enregistrer les changements
   - **Redémarrer** la machine pour finaliser l'application du nouveau nom   

![image](https://github.com/user-attachments/assets/e1f3a939-2ec9-4cfd-b7ff-0a7e12b9c336)   

## 4. Configuration du Domain Controller

**Important** : Les opérations suivantes sont exclusivement effectuées sur la machine virtuelle serveur.

### 4.1. Ajout des rôles et fonctionnalités

#### Accès à l'assistant d'installation
1. Dans le **Server Manager**, aller dans le menu **"Manage"**
2. Sélectionner l'option **"Add Roles and Features"**   

![image](https://github.com/user-attachments/assets/8029a8b0-dab4-4c4e-b35e-df4a26d70a7b)


#### Configuration de l'installation
3. Choisir le type d'installation : **"Role-based or feature-based installation"**
4. Sélectionner le serveur de destination pour l'installation

#### Sélection des rôles
Cocher les rôles suivants :

-  **Active Directory Domain Services**
-  **DNS Server** 
-  **DHCP Server**
-  **File and Storage Services**   

![image](https://github.com/user-attachments/assets/d6c916ae-b82a-4682-acf7-f735b2f61177)


#### Validation des fonctionnalités
5. Pour chaque rôle sélectionné :
   - Cliquer sur **"Add Features"** dans la fenêtre pop-up qui apparaît
6. Dans la section des fonctionnalités :
   - Ajouter uniquement **"Group Policy Management"**
7. Cliquer sur **"Next"** pour poursuivre l'installation  

![image](https://github.com/user-attachments/assets/57c6be3d-dffe-4c7b-9e2c-cd1baf10ddc9)   

## 4.2. Configuration du Domain Controller

### Lancement de la promotion
1. Après l'installation des rôles, une **notification** apparaît dans le Server Manager
2. Cliquer sur : **"Promote this server to a domain controller"**  

![image](https://github.com/user-attachments/assets/a19d5eb8-29c5-4e74-8700-6404731d34db)


### Configuration du domaine
3. Sélectionner le type de déploiement :
   - Choisir **"Add a new forest"** (aucun domaine parent existant)
4. Définir le nom de domaine racine :
   - Saisir : **"stu04.lab"**  

![image](https://github.com/user-attachments/assets/ca64d44a-2e12-4a49-8b3e-91c580ce5f82)

### Configuration des services
5. Options DNS :
   -  Cocher l'option **"DNS server"**
6. Mot de passe DSRM :
   - Définir le **motde passe Directory Services Restore Mode**
7. Délégation DNS :
   - Ignorer la délégation DNS → Cliquer sur **"Next"**

### Paramètres avancés
8. Nom NetBIOS :
   - Conserver le nom par défaut : **"STU04"**  

![image](https://github.com/user-attachments/assets/1f3d4b0d-6ac9-4841-ba67-095e74b94b74)

9. Chemins des fichiers système :
   - Conserver les **emplacements par défaut** proposés

### Validation et installation
10. Vérification des paramètres :
    - Examiner le résumé de configuration
    - Cliquer sur **"Next"** si tous les paramètres sont corrects

11. Installation finale :
    - Cliquer sur **"Install"** pour lancer la configuration du Domain Controller

### Redémarrage   

Nous effectuons la commande "dcdiag" afin de vérifier que les connexions et le DNS sont correctement configurés     
![image](https://github.com/user-attachments/assets/8e54b596-de77-4fc1-804b-0a16af6d55e3) 

12. Une fois l'installation terminée, la machine **redémarre automatiquement** pour finaliser l'installation d'Active Directory.  

![image](https://github.com/user-attachments/assets/f191b734-6fe1-4bf8-85e4-8e715a7a6f00)   

## 5. Gestion des Organizational Units

### Objectif
Créer une structure organisationnelle propre dans Active Directory en créant les Organizational Units (OU) suivantes :

- **utilisateurs**
- **groupes** 
- **ordinateurs**

### 5.1. Création d'un Organizational Unit

#### Accès à la console d'administration
1. Dans le **Server Manager**, aller dans le menu **"Tools"**
2. Sélectionner **"Active Directory Users and Computers"**

![image](https://github.com/user-attachments/assets/191cccb5-c8f6-4103-b3fb-12fdff69edf5)


#### Création de l'OU
3. Dans la console ADUC :
   - Faire un **clic droit** sur le domaine **"stu24.lab"**
   - Sélectionner **"New"** → **"Organizational Unit"**  

![image](https://github.com/user-attachments/assets/68088626-d3ac-4bea-a8c4-6d6b34f693d3)


4. Configuration de l'OU :
   - Saisir le **nom** de l'OU (ex: "utilisateurs")
   - Cliquer sur **"OK"** pour valider la création

#### Répéter l'opération pour chaque OU nécessaire

### 5.2. Création d'un utilisateur

#### Lancement de la création
1. Dans la console ADUC :
   - Faire un **clic droit** sur l'OU **"utilisateurs"**
   - Sélectionner **"New"** → **"User"**

![image](https://github.com/user-attachments/assets/7d91676c-f2c1-4bce-87fa-e3625424254e)


#### Saisie des informations
2. Renseigner les champs obligatoires :
   - **First name** (Prénom)
   - **Last name** (Nom)
   - **User logon name** (Nom de connexion)

#### Configuration du mot de passe
3. Définir les paramètres de sécurité :
   - Saisir le **mot de passe**
   - Confirmer le mot de passe
   - Cocher **"User must change password at next logon"**

#### Finalisation
4. Cliquer sur **"Finish"** pour créer l'utilisateur

![image](https://github.com/user-attachments/assets/47986ec7-243b-483a-ba1f-084e1470a96d)  

## 5.3. Création d'un groupe

### Lancement de la création
1. Dans la console **Active Directory Users and Computers** :
   - Faire un **clic droit** sur l'Organizational Unit **"groupes"**
   - Sélectionner **"New"** → **"Group"**  

![image](https://github.com/user-attachments/assets/f38a5da2-6afc-49c7-bad6-fb22947d7333)


### Configuration du groupe
2. Renseigner les propriétés du groupe :
   - **Group name** : Saisir le nom du groupe
   - **Group scope** : Conserver **"Global"** (valeur par défaut)
   - **Group type** : Conserver **"Security"** (valeur par défaut)

![image](https://github.com/user-attachments/assets/7706ca49-7ef2-4b28-96e8-646781f78e69)


### Validation
3. Cliquer sur **"OK"** pour finaliser la création du groupe  

## 5.4. Ajout d'un utilisateur dans un groupe

### Assignation de l'utilisateur à un groupe
1. Dans la console **Active Directory Users and Computers** :
   - Naviguer vers l'OU **"utilisateurs"**
   - Faire un **clic droit** sur l'utilisateur concerné
   - Sélectionner l'option **"Add to a group..."**

### Sélection du groupe
2. Dans la fenêtre de sélection :
   - Saisir le **nom du groupe** dans le champ de recherche
   - Cliquer sur **"Check Names"** pour valider et résoudre le nom  

![image](https://github.com/user-attachments/assets/097a8c85-5a6d-4968-9de3-9202533b58f5)

3. Confirmation :
   - Le système complète automatiquement le nom du groupe
   - Cliquer sur **"OK"** pour finaliser l'ajout

### Vérification de l'appartenance
4. Contrôle de l'assignation :
   - Double-cliquer sur l'utilisateur pour ouvrir ses **propriétés**
   - Aller dans l'onglet **"Member Of"**
   - Vérifier que le groupe apparaît dans la liste des appartenances  

![image](https://github.com/user-attachments/assets/1427cbd7-44d6-483d-a489-54b9a82be8c1)   

## 6. Intégration d'un ordinateur au domaine

Nous allons maintenant procéder à l'ajout de notre seconde machine virtuelle, qui aura le rôle de station cliente au sein du domaine **stu24.lab**.

### 6.1. Configuration du serveur DNS sur le poste client

Avant l'intégration au domaine, il est nécessaire de modifier la configuration réseau du poste client pour qu'il utilise le contrôleur de domaine **WIN-SERVER** comme serveur DNS principal.

**Procédure :**
1. Accédez aux **Propriétés** de la connexion réseau
2. Modifiez les paramètres DNS
3. Saisissez l'adresse IP de **stu04-DC-01** dans le champ "Serveur DNS préféré"
4. Validez les modifications

Cette étape est essentielle pour permettre au client de résoudre les noms du domaine et de communiquer correctement avec le contrôleur de domaine.  


![image](https://github.com/user-attachments/assets/4342ed4d-0136-4c8a-bcb2-08228d18c1fa)

