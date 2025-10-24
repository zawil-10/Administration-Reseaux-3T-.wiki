# Installation de pfSense 

## Contexte 
Ce document résume les différentes étapes que nous avons suivies pour l'installation et la configuration de pfSense. 

## 3. Démarrage de la Machine Virtuelle  

Une fois s'être connecté en RDP comme détaillé ici [[Rapport Lab 1]] et sur le navigateur via https://172.31.80.204 pour avoir accès à pfSense, le résultat nous est montré par l'image ci-dessous.   

![image](https://github.com/user-attachments/assets/1e1b77ff-f513-4a04-a4db-76ad201e7a3e)

## 2. Prérequis et Accès Initial

![image](https://github.com/user-attachments/assets/10f8cf5d-ff4b-4d77-a013-7f97a103ac63)



![image](https://github.com/user-attachments/assets/ba5ad012-2b01-4c1e-87d9-c20a0495f4b0)
## 4.Configuration prés-Installation  

 1. Configuration de l'interface VLAN  

nous configurons une interface vlan en fin que afin que les machines virtuel sur notre proxmox puisse avoir acces à la connection , vu que nous on fait parti du groupe 4 comme option VLAN Tang on va mettre le 40  

![image](https://github.com/user-attachments/assets/d33faf0a-4c65-4c56-ac9a-4e7fcc3e80dd)  

 2. interfaces et Assignements    

![image](https://github.com/user-attachments/assets/96669868-9669-4dd0-8b0c-511ba0bab573)  

 2. Configuration IP des Interfaces  
Puis nous avons cliqué sur la nouvelle interface OPT2 pour la configurer et lui assigner une adresse IP.   

![image](https://github.com/user-attachments/assets/1e9d1400-cc89-49b3-83a2-e3aa101f0934)

## 6. Accès et Reconfiguration via GUI
![image](https://github.com/user-attachments/assets/6d7434f6-0031-4c19-8ec7-a10dd13f2b8d)


## 7. Configuration VLAN et Réseau VM


## 8. Règles Firewall et Sécurité

## 9. Validation de la Configuration

## 10. Finalisation


[[Retour à l'accueil|Home]]