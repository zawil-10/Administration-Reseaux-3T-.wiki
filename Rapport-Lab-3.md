# Labo Active Directory - Documentation Complète

##  Introduction
- Objectifs du laboratoire Active Directory
- Concepts fondamentaux d'AD
- Architecture déployée

##  Architecture du Domain Controller

### Spécifications techniques
- **Système d'exploitation** : Windows Server [version]
- **Nom du serveur** : [DC01?]
- **Rôle** : Domain Controller + DNS

### Configuration réseau
- **Adresse IP** : [xxx.xxx.xxx.xxx]
- **Masque** : [xxx.xxx.xxx.xxx]
- **Passerelle** : [xxx.xxx.xxx.xxx]
- **DNS** : [127.0.0.1 ou autre]

##  Installation et Configuration

### Prérequis système
- [ ] Installation Windows Server complète
- [ ] Configuration IP statique
- [ ] Renommage du serveur

### Promotion en Domain Controller
- Installation du rôle **Active Directory Domain Services**
- Installation du rôle **DNS Server**
- Exécution de `dcpromo` (si version antérieure)

### Création du domaine
- **Nom de domaine** : [ex: entreprise.local]
- **Niveau fonctionnel forêt** : [Windows Server 2012 R2?]
- **Niveau fonctionnel domaine** : [Windows Server 2012 R2?]
- **Mot de passe DSRM** : [✓ configuré]

##  Configuration du Domaine

### Structure des OU (Organizational Units)