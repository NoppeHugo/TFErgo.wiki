# Plan d'action pour mon TFE : Étapes détaillées

Pour m’assurer que mon travail sur le TFE soit bien structuré et qu’il réponde aux attentes, j’ai établi un plan d’action clair et détaillé. Voici les étapes que je vais suivre :

---

# **Phase 1 : Préparation et cadrage du projet**
**Objectif : Définir la problématique, le contexte et les intervenants pour poser des bases solides.**  
**Durée : 2 à 3 semaines**

### Analyse de la problématique

1. ### **Quels problèmes l’application résout-elle ?**
L’application que je propose centralise toutes les données dont le thérapeute a besoin :  
- Elle permet de suivre le patient grâce à un logiciel simple et intuitif.  
- Elle comble un manque de visibilité et de représentation des évolutions du patient.  
- Elle regroupe les activités dans une base de données, répondant ainsi directement à une demande client.  
- Elle est bien plus stable que le logiciel actuellement proposé par OTPro, qui est souvent critiqué pour sa lourdeur et ses pertes de données.  

2. ### **Pourquoi est-elle nécessaire ?**
- Pour combler un manque de stabilité dans les solutions actuelles comme OTPro.  
- Pour améliorer la gestion des patients et optimiser le travail des ergothérapeutes, en leur offrant une interface moderne et une solution fiable.  


---

### Identification des intervenants

3. ### **Quels sont les rôles des différentes parties prenantes ?**

1. **Client :**  
   - L’ergothérapeute, qui utilisera la solution pour :  
     - Suivre ses patients de manière plus efficace.  
     - Organiser ses rendez-vous.  
     - Suivre les progrès des patients et observer les stimulations générées par différentes activités.  

2. **Utilisateur final :**  
   - Le client, mais également d'autres ergothérapeutes intéressés par une solution plus performante.  
   - Une application qui, si bien développée, pourrait attirer une clientèle plus large.  

3. **Moi-même (développeur) :**  
   - Responsable de la conception, du développement, et de la livraison d’une solution répondant aux attentes.  
   - Je joue également le rôle d’intermédiaire entre les besoins exprimés par le client et la solution technique.  

---

### Recherche sur les solutions existantes

### **OTPro :**  
- OTPro est un outil dédié à la gestion intégrale des cabinets d’ergothérapie, couvrant :  
  - L’administration.  
  - L’orientation du raisonnement clinique.  
  - Le codage CIF et d’autres tests.  

### **Avantages et inconvénients d’OTPro :**
1. **Avantages :**  
   - Synchronisation sur le cloud.  
   - Fonctionnalités étendues adaptées aux besoins des ergothérapeutes.  

2. **Inconvénients :**  
   - Logiciel lourd et peu intuitif.  
   - Instabilité, avec des pertes de données fréquentes signalées par les utilisateurs.  
   - Manque d’ergonomie, rendant son adoption plus difficile pour certains utilisateurs.  

### **Pourquoi mon projet se distingue ?**
- **Stabilité accrue :** Mon application sera plus robuste pour éviter les pertes de données.  
- **Simplicité et ergonomie :** Une interface intuitive et rapide d’utilisation.  
- **Adaptation aux besoins spécifiques :** Une base de données structurée pour les activités, une gestion simplifiée des dossiers patients, et une génération automatique de rapports.  
- **Solution sur mesure :** Une solution sur mesure demandée par mon client qui s'adapte parfaitement aux besoins de mon client

---

# Fixation des fonctionnalités principales

### **Fonctionnalités envisagées :**
1. **Dossier patient :**  
   - Création et gestion des dossiers patients incluant :  
     - Informations personnelles.  
     - Historique des séances et des activités réalisées.  
   - Objectif : Suivi précis des patients.

2. **Suivi des activités :**  
   - Base de données regroupant toutes les activités effectuées avec chaque patient.  
   - Possibilité d’ajouter des notes et des commentaires.  
   - Fonctionnalité de recherche pour retrouver les activités liées à des objectifs spécifiques.  

3. **Génération de rapports :**  
   - Rapports automatiques détaillés basés sur l’historique du patient.  
   - Exportation des rapports au format PDF ou autre.

4. **Organisation des rendez vous :**  
   - Gestion des rendez vous par patient.  

5. **Sauvegarde en ligne :**  
   - Synchronisation des données sur le cloud pour garantir leur sécurité et accessibilité.  

6. **Partage des objectifs et activités :**  
   - Fonctionnalité permettant de partager des données entre professionnels (collaboration).  

### **Priorisation des fonctionnalités :**
1. Dossier patient (priorité haute).  
2. Suivi des activités (priorité haute).  
3. Génération de rapports (priorité moyenne, ajoutée après les bases).  
4. Sauvegarde en ligne (priorité moyenne, une fois la base locale terminée).  
5. Partage des objectifs et activités (priorité basse, ajout ultérieur).  

---

# Phase 2 : Organisation et planification du projet

### Objectif
Structurer mon travail et établir une méthodologie claire.

### Durée
1 semaine max.

---

### Définition de la méthodologie

#### Approche adoptée
- **Méthodologie utilisée** : Agile avec des sprints adaptables.
- **Organisation du travail** :
  - Le projet sera découpé en plusieurs sprints.
  - La durée des sprints est variable, déterminée par le temps restant jusqu’à la prochaine réunion avec le client. Exemple : Si la réunion a lieu dans deux semaines, le sprint durera deux semaines.
  - Chaque sprint inclura :
    - **Planification** : Définir les tâches prioritaires.
    - **Exécution** : Développer et tester les fonctionnalités prévues.
    - **Révision** : Préparer une démonstration pour le client et collecter ses retours.
- **Outils** :
  - Un tableau Kanban pour suivre les tâches.
  - Documentation régulière pour justifier les décisions et évolutions.

---

### Élaboration d’un calendrier de travail

#### Rétroplanning
1. **Analyse des besoins et cadrage** :
   - Identifier les priorités principales du client.
   - Prévoir une réunion initiale pour valider les attentes.
   - **Durée estimée** : Sprint 1 (selon date de la première réunion).

2. **Développement du MVP** :
   - Intégrer les fonctionnalités de base (dossier patient, suivi des activités, etc.).
   - Réaliser des tests unitaires pour garantir une base stable.
   - **Durée estimée** : Plusieurs sprints, chacun planifié en fonction des réunions de suivi.

3. **Amélioration et itérations** :
   - Incorporer les retours du client.
   - Ajouter des fonctionnalités supplémentaires (sauvegarde en ligne, génération automatique de rapports, etc.).
   - **Durée estimée** : Adaptée selon les retours et la complexité.

4. **Validation finale et livraison** :
   - Prévoir une phase de validation finale avec le client.
   - Effectuer les derniers ajustements avant la livraison.
   - **Durée estimée** : Dernier sprint avant la date convenue de livraison.

#### Résultat attendu
Un planning flexible et précis, ajusté en continu selon les réunions avec le client.

---

### Première version fonctionnelle (MVP) (pas encore fixé avec le client 23/01)

#### Fonctionnalités principales
1. Création d’un dossier patient :
   - Informations personnelles.
   - Historique des rendez-vous et des activités réalisées.

2. Suivi des activités et des objectifs :
   - Enregistrement des activités associées aux patients.
   - Lien entre les activités et les objectifs définis.

3. Génération de rapports :
   - Automatisation des rapports basés sur les données patient.

4. Sauvegarde en ligne :
   - Système de backup pour garantir la sécurité des données.


---

## **Phase 3 : Analyse technique et conception**
**Objectif : Concevoir la solution techniquement et établir des bases solides pour le développement.**  
**Durée : 3 à 4 semaines**

1. Problèmes avec Firestore et les Données Médicales
Firestore est un service cloud de Google, ce qui pose plusieurs problèmes pour les données de santé :

Stockage sur des serveurs Google : Même si les données sont chiffrées, elles restent sur l'infrastructure de Google, ce qui pose un problème RGPD si les serveurs sont hors Europe.
Pas conçu pour être un HDS (Hébergeur de Données de Santé) : En France, par exemple, les données médicales doivent être hébergées chez un fournisseur certifié HDS.
Accès et permissions : Firestore permet de gérer les permissions via Firebase Authentication, mais cela reste moins sécurisé qu’une base de données chiffrée et auto-hébergée.

Option 1 : Utiliser une base de données auto-hébergée avec chiffrement (Option la plus sûre et RGPD-compliant)
Une solution plus sécurisée serait d’auto-héberger ta base de données sur un serveur que tu contrôles.

🔹 PostgreSQL + Chiffrement
PostgreSQL propose du chiffrement au repos et des extensions comme pgcrypto pour chiffrer les données sensibles.
Tu peux l’héberger sur un serveur en Europe, ce qui est un gros point pour le RGPD.
Sécurisation avec OAuth2 pour gérer les accès.

Solution recommandée : Héberger PostgreSQL sur un serveur OVH ou Scaleway (tous deux RGPD-friendly et avec certification HDS pour les données médicales).

1. Architecture Sécurisée et Conforme au RGPD
Afin de garantir une infrastructure robuste et respectueuse des réglementations, j’ai identifié les éléments essentiels suivants :

Base de données auto-hébergée en Europe
→ Utilisation d’une base de données sécurisée telle que PostgreSQL ou MongoDB, hébergée sur un serveur européen (ex : OVH, Scaleway, Hetzner).

Chiffrement des données sensibles
→ Mise en place d’un chiffrement des données au repos (ex : AES-256) ainsi que d’un chiffrement des communications entre le serveur et les clients via TLS.

Authentification forte et contrôle des accès
→ Intégration d’un système de gestion des accès via des protocoles éprouvés comme OAuth2 ou OpenID Connect. L’utilisation d’un outil tel que Keycloak permettrait de gérer efficacement les autorisations et l’authentification des utilisateurs.

Sauvegardes sécurisées et récupération des données
→ Mise en place de sauvegardes automatiques des données sur un serveur distinct, avec chiffrement des backups, afin d’éviter toute perte en cas de panne ou de cyberattaque.

Hébergement certifié HDS si nécessaire
→ Pour une conformité totale aux exigences de stockage des données médicales en Europe, notamment en France, il peut être nécessaire d’opter pour un hébergement certifié HDS (Hébergeur de Données de Santé).

2. Choix de l’Hébergement
En fonction des besoins et des contraintes de l’application, deux options principales ont été envisagées :

Option 1 : Serveur VPS en Europe (OVH, Scaleway, Hetzner)
Cette solution consiste à auto-héberger la base de données sur un serveur VPS situé en Europe, garantissant ainsi un meilleur contrôle des données et une conformité aux réglementations RGPD.

 Avantages :

Contrôle total des données et de l’infrastructure.
Conformité RGPD assurée (stockage en Europe).
Coût modéré (entre 5 et 20€/mois selon le fournisseur et la puissance du serveur).
 Inconvénients :

Nécessite une gestion technique de l’infrastructure (maintenance, sécurité, mises à jour).
Responsabilité sur l’implémentation du chiffrement et de la sauvegarde des données.
Plan d’implémentation :

Sélectionner un VPS hébergé en France ou en Europe (OVH, Scaleway, Hetzner).
Installer PostgreSQL et configurer le chiffrement des données via pgcrypto.
Mettre en place un serveur d’authentification sécurisé (Keycloak ou Firebase Authentication).
Automatiser les backups et la journalisation pour garantir la récupération des données en cas d’incident.
Option 2 : Hébergeur Spécialisé en Données Médicales (HDS)
Pour garantir une conformité totale aux réglementations en matière de données de santé, il est possible d’utiliser un hébergement certifié HDS (Hébergeur de Données de Santé). Cette solution est particulièrement recommandée si l’application doit être déployée auprès de professionnels de santé (cliniques, hôpitaux, cabinets médicaux).

 Avantages :

Conformité totale avec le RGPD et la réglementation médicale.
Gestion simplifiée de la sécurité et du chiffrement.
Hébergement fiable et sécurisé, certifié pour le stockage des données médicales.
 Inconvénients :

Coût plus élevé (50-100€/mois en moyenne).
Moins de flexibilité par rapport à un hébergement VPS auto-géré.
Exemples d’hébergeurs certifiés HDS :

OVH Cloud Santé – Service d’hébergement médical en conformité avec la réglementation.
Scaleway Health – Infrastructure cloud sécurisée pour les données de santé.
Chino.io – API clé en main pour stocker et gérer des données médicales en toute conformité.

3. Choix Final pour le Projet
Après analyse des différentes options, la solution retenue est la suivante :

À court terme (pendant le développement et la phase de test) : utilisation d’un serveur VPS en Europe (ex : OVH, Scaleway, Hetzner) avec PostgreSQL auto-hébergé. Cette solution permet de garantir la conformité RGPD tout en gardant un contrôle total sur les données, sans coût excessif (environ 5 à 20€/mois).
À moyen et long terme (déploiement réel et utilisation par les professionnels) : si l’application est adoptée par des structures médicales, migration vers un hébergement HDS afin d’assurer une sécurité et une conformité maximales pour le stockage des données de santé.
 Avantages de cette approche :
 Solution économique pendant le développement.
 Contrôle total sur les données et respect du RGPD.
 Possibilité d’évoluer facilement vers un hébergement certifié HDS en cas de besoin.

Ainsi, le choix d’un VPS en Europe avec PostgreSQL constitue la meilleure solution à court terme, offrant un bon compromis entre coût, sécurité et flexibilité, tout en préparant une éventuelle transition vers une infrastructure certifiée pour les données de santé à l’avenir.

1. **Comparaison des technologies**  
   - Étudier les outils et frameworks potentiels :  
     - Bases de données, langages de programmation, outils de sauvegarde, etc.  
   - **Résultat attendu :** Une analyse comparative argumentée pour justifier mes choix.

2. **Schéma de conception**  
   - Réaliser des schémas UML :  
     - Cas d’utilisation, diagrammes de classes, schémas de séquences.  
   - Concevoir la structure de la base de données avec un schéma clair.  
   - **Résultat attendu :** Des diagrammes lisibles et bien expliqués.

3. **Maquette de l’application**  
   - Créer des maquettes d’interface utilisateur pour visualiser l’application :  
     - Page d’accueil, gestion des patients, génération de rapports, etc.  
   - **Résultat attendu :** Des maquettes intuitives et bien pensées.

---

## **Phase 4 : Développement itératif**
**Objectif : Développer progressivement les fonctionnalités clés.**  
**Durée : 10 à 12 semaines**

1. **MVP (Minimum Viable Product)**  
   - Développer les fonctionnalités de base (par exemple, création de dossiers patients et sauvegarde locale).  
   - **Résultat attendu :** Une application utilisable dans sa version minimale.

2. **Développement incrémental**  
   - Ajouter progressivement des fonctionnalités plus complexes :  
     - Sauvegarde en ligne.  
     - Génération automatique de rapports.  
     - Partage des activités et objectifs.  
   - **Résultat attendu :** Une application complète et fonctionnelle.

3. **Tests unitaires et validation technique**  
   - Rédiger et exécuter des tests unitaires pour chaque fonctionnalité.  
   - **Résultat attendu :** Un système robuste et bien validé.

---

## **Phase 5 : Validation et sécurité**
**Objectif : Vérifier que l’application répond aux attentes et respecte les normes de sécurité.**  
**Durée : 3 à 4 semaines**

1. **Stratégie de validation**  
   - Effectuer des tests fonctionnels et des validations avec des utilisateurs finaux.  
   - **Résultat attendu :** Une section du rapport décrivant les validations effectuées.

2. **Analyse de sécurité et conformité RGPD**  
   - Identifier les données sensibles et proposer des mesures de sécurité adaptées (chiffrement, contrôle des accès).  
   - **Résultat attendu :** Une analyse de sécurité solide.

---

## **Phase 6 : Rédaction du rapport et préparation de la soutenance**
**Objectif : Préparer un rapport impeccable et une soutenance convaincante.**  
**Durée : 4 à 5 semaines**

1. **Rédaction progressive**  
   - Rédiger chaque section du rapport en parallèle avec les étapes réalisées.  
   - **Résultat attendu :** Un rapport structuré, clair et sans fautes.

2. **Préparation de la soutenance**  
   - Créer une présentation professionnelle et bien structurée :  
     - Problématique, méthodologie, résultats, perspectives.  
   - Répéter plusieurs fois pour maîtriser mon discours.  
   - **Résultat attendu :** Une soutenance fluide et convaincante.

