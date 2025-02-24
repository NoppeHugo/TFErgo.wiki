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
