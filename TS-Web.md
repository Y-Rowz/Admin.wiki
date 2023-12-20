# Rapport de Troubleshooting

## Informations personnelles
- **Nom :** ISTAS
- **Prénom :** LOAN
- **Date :** 17/12/23
- **Classe :** 2TL2

## Introduction
Ce document expose le processus de résolution de divers problèmes rencontrés sur le réseau, basé sur les signalements d'un utilisateur. Chaque situation est examinée méthodiquement avec des outils spécifiques pour parvenir à des solutions efficaces.

## Situation 1
#### _Outils utilisés_
- **Links** : Employé tout au long pour tester le service Web de `www.formation.lab.`

### Symptômes Collectés
- En tentant de démarrer le serveur web avec la commande `apache2ctl start`, après avoir lancé les serveurs DNS, DHCP et SOA, une erreur est survenue. Elle indiquait l'absence du module Multi-Processing Module (MPM), crucial pour la gestion des connexions réseau et des requêtes HTTP dans Apache.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/143bbb9c-3299-406a-9842-271b5f32e33a)

- La résolution impliquait la création des dossiers manquants (`/etc/apache2/mods-enabled`) et l'activation des modules requis, notamment mpm_prefork et authz_core.

- Activation des modules avec les commandes suivantes :

   `a2enmod mpm_prefork`

   `a2enmod authz_core`

- De plus, en examinant le fichier de configuration Apache, une erreur de port (8080 au lieu de 80) a été identifiée et corrigée.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/3964ee4a-6aa0-4766-b51a-535c54725dc4)

### Analyse et Explication du Problème
- L'absence des dossiers `mods-enabled` et `sites-enabled` empêchait l'activation des modules et des sites, générant l'erreur initiale.

- Une configuration incorrecte du port d'écoute d'Apache a été identifiée comme la cause de l'erreur 8080.

### Proposition de Solution
- Pour résoudre ces problèmes :

1. Créer les dossiers manquants et activer les modules nécessaires :

`mkdir /etc/apache2/mods-enabled`

`mkdir /etc/apache2/sites-enabled`

`a2enmod mpm_prefork`

`a2enmod authz_core`

2. Modifier le fichier de configuration `apache2.conf` pour corriger la directive `Listen 8080` en `Listen 80.`

### Résultats Attendus
- Suite à ces ajustements, Apache devrait démarrer correctement sur le port standard HTTP (80), rendant les pages web accessibles sans erreur.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/2ab2269b-818c-4a63-a920-371cbbc857e2)

## Situation 2
#### _Outils Utilisés_
**Links** : Comme dans la situation 1.

**Wireshark** : Employé pour analyser les paquets réseau et détecter des erreurs dans les protocoles applicatifs. Utilisé pour analyser les requêtes HTTP afin de voir la différence entre les deux commandes (avec et sans `/index.html`)

### Symptômes Collectés
- Lors de l'utilisation de la commande `links http://www.formation.lab.`, une erreur 404 a été rencontrée, tandis que l'ajout de `/index.html` résolvait le problème.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/abc1ac09-7fa5-4981-8667-b318c331be43)

- L'analyse avec Wireshark a révélé que l'accès à `http://www.formation.lab/index.html` était réussi, mais sans spécifier `index.html`, une réponse 404 du serveur était obtenue.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/ec071595-50dd-4013-813d-45e771d4ad46)

***

![image](https://github.com/Y-Rowz/Admin/assets/146989128/da912d5d-7465-4e52-8cc3-80ce0138866b)

### Analyse et Explication du Problème
- La configuration d'Apache ne permettait pas de servir un fichier par défaut (`index.html`) en l'absence de chemin spécifique, provoquant l'erreur 404.

- Après la résolution initiale, un problème avec la gestion des types MIME par Apache a été identifié, affichant le contenu HTML comme du texte brut.

### Proposition de Solution
1. **Configuration de `DirectoryIndex` dans Apache :**
   - Ajout de la directive `DirectoryIndex index.html` dans `apache2.conf` pour permettre à Apache de servir automatiquement `index.html` en l'absence de chemin spécifique.
   
2. **Activation du Module dir :**
   - Utilisation de la commande `a2enmod dir` pour activer le module gérant `DirectoryIndex`.
   
3. **Résolution du Problème de Type MIME :**
   - Activation du module `mime` avec `a2enmod mime` pour permettre à Apache d'identifier et servir correctement les fichiers HTML avec le type MIME `text/html`.
   
4. **Redémarrage d'Apache :**
   - Redémarrage du serveur Apache avec `apache2ctl start` pour appliquer les modifications.
   
5. **Vérification :**
   - Test de l'accès à `http://www.formation.lab` via la commande **links** pour confirmer la résolution du problème.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/540d6e3e-c7c1-44a3-948d-794888abf7b6)