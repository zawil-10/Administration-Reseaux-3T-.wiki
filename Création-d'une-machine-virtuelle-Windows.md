# Création d'une Machine Virtuelle Windows Server 2022

## Contexte
Ce document détaille la procédure complète pour déployer une machine virtuelle Windows Server 2022 sur l'infrastructure Proxmox.

## Procédure de création

### Étape 1 : Lancement de la création
1. Naviguer vers l'onglet **"Virtual Machine"**
2. Cliquer sur le bouton **"Create VM"**

### Étape 2 : Configuration générale
- **Node** : `hyp-stu-0402`
- **VM ID** : `204`
- **Name** : `Windows`  

![image](https://github.com/user-attachments/assets/a5bd3562-9cfb-4d47-a32b-20de8896857a)

### Étape 3 : Configuration du système d'exploitation
- **Storage** : ``
- **ISO Image** : `SERVER` 
- **Drivers VirtIO** : 
  -  Cocher **"Add additional drive for VirtIO drivers"**
  - Sélectionner l'ISO VirtIO stockée sur `directory`  

![image](https://github.com/user-attachments/assets/88d659a5-8ee1-48a4-a177-dbb0e606bb6c)


### Étape 4 : Paramètres système
- **Graphic card** : `default`  

![image](https://github.com/user-attachments/assets/a5632a0d-592f-4fe8-ae2c-858c39f54009)


### Étape 5 : Configuration des disques
- **Disk size** : `50 GiB`
- **Autres paramètres** : Valeurs par défaut  

![image](https://github.com/user-attachments/assets/24a9224b-ecaa-4da7-a47e-c0852619bb96)


### Étape 6 : Allocation processeur
- **CPU** : Paramètres par défaut

![image](https://github.com/user-attachments/assets/d68b8231-4d15-49cb-8f75-4ac5eb52bb70)


### Étape 7 : Allocation mémoire
- **Memory** : `2 GiB`  

![image](https://github.com/user-attachments/assets/af27da5b-a6bf-4410-b0bb-30939de3fc55)

### Étape 8 : Configuration réseau
- **Bridge** : `mig`
- **VLAN** : `201`    

![image](https://github.com/user-attachments/assets/2b466214-fd58-4735-996d-d8e4538b81f2)   

### Étape 9 : Confirmer

![image](https://github.com/user-attachments/assets/351d6e88-ab9f-416f-8fe7-0bdb7b33a611)

