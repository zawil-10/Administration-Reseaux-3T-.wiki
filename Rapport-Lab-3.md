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

Le premier sera créé sur notre hyperviseur "hyp-stu-131". Pour cela, nous accédons à l'onglet "Disks", puis au sous-onglet "Directory". Nous cliquons sur le bouton "Create: Directory", puis sélectionnez le premier disque disponible comme emplacement de stockage et n'oubliez pas de le nommer.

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
Nous devons maintenant créer notre VM (machine virtuel) qui va nous servir de Windows server. Dirigez-vous vers cette procédure pour réaliser cela : [Création d'un Windows Server](https://github.com/zawil-10/Administration-Reseaux-3T-/wiki/Installation-de-Windows-Server)

## Etape 4
Maintenant que notre VM est installe, Lancez-la et suivez cette procédure pour réaliser la configuration de votre "Windows Server" : [Procédure d'installation de notre Windows Server](****************************************************)

## Etape 5
Une fois que vous vous êtes log in à votre machine, patientez un petit peu et une fenêtre va s'ouvrir avec le logiciel Server Manager. Vous pouvez ensuite vous diriger vers le menu à droite dans "Local Server". Cela doit ressembler à quelque chose comme ça : 
Nous reviendrons vers le menu local plus tard car d'abord nous devons paramètrer notre connexion à internet. Pour ce faire dirigez-vous dans l'explorateur de fichier et dans disque `D:/` et lancer le programme `virtio-win-gt-x64` Voici un tuto rapide pour initialisation du programme.




## Etape 6
Nous devons maintenant attribuer une adresse ip à notre machine, pour ce faire dirigez-vous dans le **Controle Panel** > **Network et Internet** > **Network and sharing center** et cliquez sur **Change adapter settings** ici :  

Appuyez ensuite avec un click droit sur **Ethernet** et selectionnez **Status** comme ceci :  

  
Cliquez ensuite sur **Properties** comme ceci :  

  

Selectionnez ensuite **Internet Protocole Version 4** et cliquez sur **properties**



Remplissez ensuite avec vos adresse ip  


## Etape 7
Revenons maintenant à notre menu de base qui se trouve sur le Server manager puis dans **local server** pour configurer les chose suivantes: 
* Changez le nom de votre serveur. 
* Configurez le bon fuseau horaire.

---
### Configurez le bon fuseau horaire

Voici la liste des instructions:
1. Cliquez sur la date en bleu à côté de Time zone.
2. Puis appuyez sur Change time zone.
3. Selectionnez votre fuseau horaire, ici Brussels
4. Confirmez ensuite avec OK


---
### Changez le nom de votre serveur

Voici la liste des instructions:
1. Cliquez sur le nom en bleu à côté de Computer name.
2. Puis appuyez sur Change.
3. Mettez le nom que vous souhaitez
4. Confirmez ensuite avec OK



Vous pouvez aussi ajouter un domain.



## Etape 8 : Configuration des Roles et des Features  

Nous allons maintenant choisir les rôles et les features qui nous permettront le bon fonctionnement de nos différents services comme le DHCP, DNS et AD-DS (Active Directory Domain Services). Si nous ne les installons pas, ils n'apparaîtront pas sur notre Server Manager.


---
### Server roles
Nous allons maintenant choisir les roles que nous voulons pour notre serveur dans notre cas nous avons besoin de: 
* AD-DS (Active Directory Domain Services)
* DHCP
* DNS
* File and Storage Services
---
### Ajout AD-DS (Active Directory Domain Services)

---
### Ajout DHCP Server

---
### Ajout DNS Server

---
### Features

---
### AD-DS
  
**appuyez sur next pour le reste, jusqu'à confirmation**
---
### Confirmation de la configuration

---
### Progression d'installation


## Configuration du contrôleur de domain
Une notification est maintenant apparu dans notre boîte de notification. Cliquez sur le petit drapeau en haut à droite et cliquez sur `Promote this server to a domain controller`


Un fois l'installation terminer la VM va redemarrer et on peut voir ceci au lancement de notre Windows 



## Création des différentes parties de Active Directory
Nous allons maintenant nous occuper de créer les différentes intervenants de notre Active Directory. Tout d'abord nous aurons les utilisateurs qui sont souvent associés aux employés. Ensuite, nous aurons les groupes qui vont nous permettre de regrouper nos utilisateurs. Pour finir, nous aurons les ordinateurs qui vont représenter les différentes machines de notre système. Petit récap, nous aurons donc:  
* utilisateurs
* groupes
* ordinateurs

### Création utilisateurs
Nous allons commencer par les utiliseurs. Pour ce faire, rendez-vous dans sur la machine Server et suivez ces étapes:  

    

  Nous allons dans form13.lab, faites clique-gauche dessus, sélectionnez ensuite la création d'un nouvel objet (le carré rouge au-dessus sur la capture d'écran qui suit)  

  ![image](https://github.com/user-attachments/assets/35cbcf0e-25f8-4807-9a4b-23832c80cfab)  

  Vous allez vous diriger sur le nouveau dossier que nous venons de créer **utilisateurs**, ensuite vous pouvez sélectionner la création d'un nouvel utilisateur (rectangle rouge au-dessus de la capture d'écran qui suit)  

 

  Une fenêtre va alors apparaître, et vous devez rentrer les informations suivantes:  
  1. Votre Nom
  2. Votre Prénom
  3. Votre Nom et Prénom
  4. Le début de votre mail
  5. Votre ID de connexion windows  

  ![image](https://github.com/user-attachments/assets/384dff01-7979-4a1d-adb4-dc2d5b494014)  

  Vous allez ensuite devoir choisir un mot de passe pour le compte que vous venez de créer. Petit conseil, utilisez un mot de passe robuste et sélectionnez l'option 'User must change password at next logon' ce qui permettra à l'utilisateurs de modifier sont mot de passe à la première connexion.  




### Création d'un groupe
Nous allons ensuite créer un groupe pour nos utilisateurs. Pour ce faire, rendez-vous dans sur la machine Server et suivez ces étapes:   

  Vous devez alors faire comme pour les utilisateurs, dans le répertoire `form13.lab` nous allons ajouter un dossier **groupes**. Comme ceci:  
 

  Appelez le **groupes**  


  Nous allons ensuite créer notre groupe dans le répertoire, pour ce faire cliquez-gauche sur le nouveau dossier **groupes** et cliquez sur la petite icone dans le rectangle rouge au-dessus sur l'image ci-dessous. Comme ceci:  
 

  Une fenêtre va alors apparaître, vous devez renseigner un nom et le reste peut être laisser par défaut. Comme ceci:  
 



### Assignation de notre utilisateur dans notre groupe
Nous allons maintenant assigner l'utilisateur que nous venons de créer à notre groupe. Pour ce faire, suivez les étapes qui suivent:  


  Sur notre dossier utilisateurs, faites un clique-gauche et regardez ensuite dans la fenêtre à droite. Vous devriez voir l'utilisateur que vous avez créé précédemment. Cliquez dessus et sélectionnez la petite icone en haut dans le carré rouge sur l'image qui suit. Comme ceci:  

  
  Une fenêtre va alors apparaître, vous pouvez laisser les 2 paramètres du dessus par défaut. Dans le paramètre du dessous, vous devez renseigner le nom de votre groupe. Comme ceci:  

 


## Configuration de la machine client
Nous allons maintenant configurer la machine qui va nous servir de client. Pour cela nous allons réutiliser notre ISO windows server pour avoir une machine windows mais nous n'exploiterons pas les fonctionnalités Server Controller. Une fois notre machine installée (Vous pouvez refaire à l'identique les premières Etapes pour creer votre VM), nous devons lui attribuer une ip tout comme la machine server mais cette fois elle doit être dans le sous-réseaux `10.13.2.0` et on doit **ABSOLUMENT** lui donner l'ip de la machine server (`10.13.1.1`) comme DNS. Voir ci-dessous.  



Une fois votre machine redemarrée, vous pouvez comme pour la machine server aller lui donner un nom et un domaine, qui dans notre cas sera celui de notre windows server `formation-13.lab`. Voir les étapes ci-dessous   

  Vous pouvez double-cliquer sur le nom en bleu.  

 

  N'oubliez pas d'appliquer sur OK.  

  

   Après cela une fenêtre vous demandant un mot de passe et votre nom d'utilisateur va s'ouvrir, il s'agit du mot de passe et du nom d'utilisateur que vous avez assigné à votre utilisateur du côté du Server.  

  

  Vous devez alors recevoir un message de confirmation comme ceci:  


## Déplacement de la machine dans l'Organizational Unit
Nous allons maintenant déplacer l'ordinateur que nous venons de connecter à notre domaine (notre machine client) vers l'Organizational Unit. Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:   

   

  Une fenêtre comme celle-ci va alors s'ouvrir, vous pouvez vous diriger dans **Computers** pour voir que votre machine client à bien été détecté  

   

  Vous pouvez maintenant faire glisser notre machine **WIN-CLIENT** en maintenant votre click-droit souris et le faire glisser dans **ordinateurs**. Une fois cela fait vous devriez recevoir un message d'alert comme ceci qui vous pouvez accepter en cliquant sur "Yes"  



## Implémentation du GPO (Group Policy Object)
C'est un outil qui va nous servir à contrôler les paramètres des utilisateurs et ordinateurs dans notre réseau. Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:  


 

  Une fenêtre comme celle-ci devrait s'ouvrir, où vous pouvez déjà vous diriger dans Domains > formation-13.lab > Group Policy Objects. Vous pouvez ensuite double cliquer sur Group Policy Objects.  



  Une fois dedans, vous pouvez voir à votre droite qu'il existe déjà 2 fichiers de Policy, nous allons en creer un nouveau. Pour ce faire, cliquez droit et selectionnez "New". Comme ceci:  
  

  Vous pouvez la nommer comme vous le souhaitez, ici nous l'appelons "Groupe 13 Policy".  




## Implémentation du NTP (Network Time Protocol)
Il va nous servir ici à synchroniser l'heure entre nos différents appareils (client), ce qui est indispensable au bon fonctionnement de certaines applications. Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:  



  

  Toujours au niveau de nos "Group Policy Objects" comme pour la configuration de notre GPO. Nous allons maintenant faire clique-droit sur la Policy que nous venons de creer qui devrais s'appeller "Group13 Policy" et selectionner **Edit**. Comme ceci:  

  
  Vous allez apparaître sur une fenêtre comme cela et vous pouvez alors vous diriger dans `Computer Configuration > Policies > Administrative Templates... > System > Windows Time Service > Time Providers`. Comme ceci:  
 

  Vous pouvez alors cliquer-gauche sur 'Time Providers'  

    

  Vous allez alors votre à votre droite qu'il y a 3 fichiers dans le dossier 'Time Providers'. Voici ce qu'il faut faire sur chaque de ces fichiers:  
  1. Faites un double click dessus et activez l'option Enable qui se trouve à droite.
  2. Faites un double click dessus et activez l'option Enable qui se trouve à droite.
  3. Ne faites rien dessus.  

  

  Vous pouvez alors vérifier que vos 2 fichiers sont bien passé en 'Enabled'  

 



## Configuration de la Password Policy (politique de mot de passe)
C'est un ensemble de règles pour renforcer la sécurité des mots de passe pour nos comptes utilisateurs (client). Pour ce faire, restez dans le menu où nous étions précédemment et suivez ces étapes:  


  vous pouvez alors vous diriger dans `Computer Configuration > Policies > Windows Settings > Security Settings > Password Policy` et cliquer gauche sur Password Policy. Comme ceci:  

  
  Vous allez alors voir sur votre droite, qu'il y a plusieurs fichier dans le dossier 'Password Policy', celui qui nous intéresse s'appelle **Password must meet complexity requirements**. Vous pouvez double-cliquer dessus. Comme ceci:  

 

  Vous devez maintenant 'Enabled' cette fonctionnalité. Comme ceci:  

  



## Configuration du RDP
Nous allons utiliser ce protocole qui permet de se connecter et de contrôler un ordinnateur à distance via une interface graphique. Il va surtout servir à l'administation. Pour ce faire, restez toujours dans le menu où nous étions précédemment et suivez ces étapes:  

  vous pouvez alors vous diriger dans `Computer Configuration > Policies > Administrative Templates:... > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections` et cliquer gauche sur Connections. Comme ceci:  

  

  Vous allez alors voir sur votre droite, qu'il y a plusieurs fichier dans le dossier 'Connections', celui qui nous intéresse s'appelle **Allow users to connect remotely by using Remote Desktop Service**. Vous pouvez double-cliquer dessus. Comme ceci:  

  

  Vous devez 'Enabled' cette fonctionnalité. Comme ceci:  

 

## Application d'un GPO à un groupe
Maintenant que nous avons modifié les paramètres de notre GPO, nous allons le lier au groupe "groupe13" afin que les politique configurées s'appliquent à tous les membres de ce groupe. Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:    

  
  Dirigez-vous alors dans `Domains > formation-13.lab > groupes`. Faites un clique-droit sur 'groupes' et cliquez sur **Link an Existing GPO**. Comme ceci:  

  

  Une fenêtre va alors apparaître, et vous devez selectionner notre groupe de politique c'est-à-dire 'Group13 Policy' et appuyer sur 'OK'. Comme ceci:     

  Dirigez-vous alors dans `Domains > formation-13.lab > Group Policy Objects > [votre policy]`. Faites un clique-gauche sur '[votre policy]'. Comme ceci:  


  Vous pouvez alors regarder dans la fenêtre à droite le menu s'ouvrir. Nous allons devoir ajouter notre groupe au 'Policy Group' que nous avons créé en cliquant sur **Add...**. Comme ceci:  
 

  Une fenêtre va alors s'ouvrir, et nous allons devoir selectionner notre groupe et vérifier s'il existe en appuyant sur 'Check Names'. Une fois votre groupe vérifié, vous pouvez cliquer sur 'OK'. Comme ceci:  


  Nous allons enlever 'Authenticated Users' pour que seuls les utilisateurs connectés qui font parties du groupe "groupe13" puissent utiliser ce GPO. Comme ceci:  
 

  Deux message de confirmation vont alors apparaîtres, vous pouvez appuyer sur 'Yes' pour les deux. Comme ceci:  




### Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group ?  

- **Security Group** : Sert à donner des permissions d’accès à des ressources (par exemple, un dossier partagé ou une imprimante).  
- **Distribution Group** : Sert uniquement à envoyer des emails à un groupe d’utilisateurs (comme une liste de diffusion).  

#### Les différents scopes d’un Security Group :  
Il y a trois niveaux d’utilisation (ou *scopes*) pour un Security Group :  
1. **Domain Local** : Utilisable uniquement dans le domaine où il a été créé.  
2. **Global** : Fonctionne dans tout l’Active Directory où il a été créé, mais limité à ce domaine.  
3. **Universal** : Fonctionne partout dans la forêt Active Directory.  

---

## Références
Site qui parle de io-error
https://forum.proxmox.com/threads/getting-io-error-on-vm.123348/
Site qui parle du systeme de log journalctl
https://forum.proxmox.com/threads/how-to-see-logs-of-vim-in-proxmox-console.139427/

