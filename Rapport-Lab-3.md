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
Nous devons maintenant créer notre VM (machine virtuel) qui va nous servir de Windows server. Dirigez-vous vers cette procédure pour réaliser cela : [Création d'un Windows Server](https://github.com/zawil-10/Administration-Reseaux-3T-/wiki/Installation-de-Windows-Server)

## Etape 4
Maintenant que notre VM est installe, Lancez-la et suivez cette procédure pour réaliser la configuration de votre "Windows Server" : [Procédure d'installation de notre Windows Server](****************************************************)

## 2.2. Connexion au compte administrateur

### Étape de connexion initiale
Une fois la machine virtuelle démarrée, l'écran de connexion Windows Server apparaît.

**Actions à effectuer :**
- Sélectionner l'utilisateur **Administrator**
- Saisir le mot de passe défini lors de l'installation
- Cliquer sur "Se connecter"   

[!image](https://github.com/user-attachments/assets/ff6f5507-81e9-45bb-80e9-ec40a107526a)

