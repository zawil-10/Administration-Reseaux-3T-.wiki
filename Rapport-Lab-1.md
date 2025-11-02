# Rapport Lab 1 - Installation et découverte de Proxmox

##  Contexte

Ce rapport détaille la procédure à suivre pour la réalisation du labo 1, qui porte sur l'installation et la découverte de Proxmox.   

##  Procédure 

### 1. Connexion sur l'interface graphique de l'hyperviseur Proxmox
Tout d’abord, nous nous connectons via un navigateur à l’interface graphique en utilisant le lien suivant :  
[https://hyp-01.lab.ephec-ti.be](https://hyp-01.lab.ephec-ti.be)

Une fois la fenêtre de connexion affichée, nous nous identifions avec les informations suivantes :

- **Nom d’utilisateur** : `stu04`  
- **Mot de passe** : **************  
- **Serveur d’authentification** : *Proxmox VE*

![image](https://github.com/user-attachments/assets/b9df7942-d95f-458b-a022-c4639682dbf6)


### 2. Lancement de la machine virtuelle
Une fois connectés à l’interface de Proxmox, nous pouvons repérer la machine virtuelle **"hypps0401"** (correspondant au groupe n°4 pour le Labo 1)  
En cliquant sur cette machine virtuelle, puis en accédant à l’onglet **Console**, il suffit d’appuyer sur le bouton **“Start Now”** pour démarrer la machine.   

![image](https://github.com/user-attachments/assets/97bb64b8-83cd-43fb-93d8-fe37380518e7)

### 3. Installation de Proxmox
Une fois la machine virtuelle démarrée, nous avons procédé à l’installation de Proxmox.  
La procédure d’installation est disponible en suivant ce lien  : [[Installation de Proxmox]]  

### 4. Connexion à la machine virtuelle
Une fois l’installation de **Proxmox** terminée, nous pouvons nous connecter à la machine virtuelle.

**Paramètres de connexion :**
- **Identifiant** : `root`  
- **Mot de passe** : notre mot de passe personnel  

Après la connexion, il est possible d’accéder à l’interface graphique de **Proxmox** depuis un navigateur web, en utilisant l’adresse IP de la machine virtuelle.  

Pour effectuer cette opération, nous devons d’abord établir une **connexion à distance (RDP)** vers une machine située sur le réseau local (**LAN**) du laboratoire.

>  **Remarque importante :**  
> La connexion RDP ne fonctionne que si l’on utilise :
> - une machine de l’**EPHEC**, ou  
> - une machine personnelle connectée à l’EPHEC via le **Bureau Virtuel**.

### 5. Connexion RDP
### Connexion via le portail EPHEC et accès au Bureau à distance

Une fois identifiés sur le **portail EPHEC** pour accéder au **Bureau Virtuel (VDI)**, nous ouvrons la barre de recherche de Windows et tapons **“Connexion Bureau à distance”**.  
Lorsque l’application s’affiche, nous la sélectionnons, puis nous renseignons l’adresse de connexion correspondant à notre groupe.

Dans notre cas, nous avons utilisé l’adresse suivante :  
`193.190.65.82:33891`  
(car nous faisons partie du **groupe 4**).   

  
![image](https://github.com/user-attachments/assets/96bcaf41-1a8d-4a55-901b-95eda401b31e)   


Lors de la connexion, un message d’avertissement s’affiche indiquant qu’il est **impossible de vérifier l’identité de l’ordinateur distant**.  
Il s’agit d’un avertissement normal lié au certificat de sécurité.  
Dans ce cas, il suffit de cliquer sur **“Oui”** pour poursuivre et établir la connexion.  

![image](https://github.com/user-attachments/assets/d15aceb3-4944-4d09-8f8e-51ec671efe8c)   

### Connexion à l’hyperviseur

Nous pouvons dès lors nous connecter à notre **hyperviseur**.

**Paramètres de connexion :**
- **Session** : `Xorg`  
- **Nom d’utilisateur** : `stu04`  
- **Mot de passe** : *********************   

![image](https://github.com/user-attachments/assets/56c5ece7-982d-4d3b-bdc2-5bb71460e779)


### 6. Accès à l’interface graphique de Proxmox  

Une fois connectés en **RDP**, nous pouvons accéder à l’interface graphique de **Proxmox**.  
Pour cela, il suffit d’ouvrir un navigateur web et de se rendre à l’adresse suivante :  
[https://172.31.80.4:8006](https://172.31.80.4:8006),  
qui correspond à l’adresse IP de la machine virtuelle.

Nous saisissons ensuite les paramètres de connexion suivants :

- **Nom d’utilisateur** : `root`  
- **Mot de passe** : *************  
- **Realm** : `Linux PAM`  
- **Langue** : `English (English)`   

![image](https://github.com/user-attachments/assets/b3b352f7-e784-4bb7-aa41-f8bce59befd7)   

### 7. Connectivité avec le pare-feu

Une fois connectés à l’hyperviseur, nous vérifions si la connexion avec le **pare-feu** a bien été établie.

![image](https://github.com/user-attachments/assets/126cecd5-df1c-4906-b292-c366890c692c)

### 8. configuration du reseau   

Une fois connectés à notre **hyperviseur**, nous allons créer un **Linux Bridge** en conservant les paramètres par défaut.  
Ce bridge nous servira ultérieurement pour la configuration réseau.

Pour ce faire, nous accédons à l’onglet **“Système”**, puis à la section **“Réseau”** de notre hyperviseur.

#### Étapes de création du Linux Bridge :
1. Cliquer sur le bouton **“Créer”**  
2. Sélectionner **“Linux Bridge”**  
3. Indiquer le nom du bridge : `vmnets`  
4. Cliquer sur **“Créer”** pour valider la création  
5. Enfin, cliquer sur **“Apply Configuration”** afin d’appliquer les modifications     

![image](https://github.com/user-attachments/assets/5f7ba5cd-d4f9-44bc-bd20-a0f28209c84d)  

#### Étapes de création du Linux VLAN :  
Après s'être dirigé dans l'onglet "Network"
1. Cliquer sur le bouton **"Créer"**
2. Sélectionner **"Linux VLAN"** 
3. Indiquer le nom du bridge : `vmnets.40`
4. Attribuer l'adresse IP et le masque
5. Cliquer sur **"Créer"** pour valider la création
6. Cliquer sur **"Apply Configuration"** pour appliquer les modifications

![image](https://github.com/user-attachments/assets/cb615979-4d19-477d-8c3c-04f29ea4cd4b)   

Après la création de notre **Linux Bridge**, nous pouvons désormais créer le **VLAN 40** sur l’hyperviseur.  

Ensuite, nous allons dans la console de l'hyperviseur afin de tester la connectivité en effectuant un ping sur l'adresse IP suivante : 10.4.0.254
![image](https://github.com/user-attachments/assets/489e7458-6ac2-4810-af07-e38017005f5b)



[[Retour à l'accueil|Home]]  