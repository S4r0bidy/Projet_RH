# TO DO LIST COMPLET — Enterprise TechMada (Système RH interne)

## 1. Présentation du projet

### Objectif

Développer une application web de gestion des congés permettant :

* aux employés de soumettre des demandes de congé,
* aux responsables RH de valider ou refuser les demandes,
* aux administrateurs de gérer tout le système.

### Fonctionnalités principales

* Authentification et gestion des rôles
* Gestion des demandes de congé
* Validation RH
* Gestion automatique du solde de congés
* Tableau de bord administratif
* Gestion des employés et départements

---

# 2. PLANIFICATION GÉNÉRALE

## Phase 1 — Analyse et préparation

### Analyse fonctionnelle

* [ ] Lire entièrement le cahier des charges
* [ ] Identifier les fonctionnalités obligatoires
* [ ] Identifier les fonctionnalités bonus
* [ ] Définir les rôles utilisateurs
* [ ] Définir les règles métier
* [ ] Définir le flux des demandes de congé
* [ ] Définir les statuts possibles des demandes
* [ ] Définir les types de congés
* [ ] Définir les contraintes de sécurité

---

# 3. CONCEPTION DE LA BASE DE DONNÉES (SQlite)

## Modélisation

### Entités principales

* [ ] Table utilisateurs
* [ ] Table employés
* [ ] Table responsables RH
* [ ] Table administrateurs
* [ ] Table départements
* [ ] Table types_conges
* [ ] Table demandes_conges
* [ ] Table historiques
* [ ] Table soldes_conges

### Champs à prévoir

#### Utilisateurs

* [ ] id
* [ ] nom
* [ ] prénom
* [ ] email
* [ ] mot_de_passe
* [ ] rôle
* [ ] statut
* [ ] date_creation

#### Départements

* [ ] id
* [ ] nom_departement
* [ ] description

#### Types de congés

* [ ] id
* [ ] libelle
* [ ] nombre_jours
* [ ] description

#### Demandes de congés

* [ ] id
* [ ] employe_id
* [ ] type_conge_id
* [ ] date_debut
* [ ] date_fin
* [ ] motif
* [ ] statut
* [ ] commentaire_rh
* [ ] date_creation
* [ ] date_validation

#### Soldes de congés

* [ ] id
* [ ] employe_id
* [ ] nombre_jours_restants
* [ ] année

### Relations

* [ ] Relation employé → département
* [ ] Relation employé → demandes
* [ ] Relation demande → type de congé
* [ ] Relation employé → solde
* [ ] Relation RH → validation des demandes

### Scripts SQL

* [ ] Créer les scripts CREATE TABLE
* [ ] Ajouter les clés primaires
* [ ] Ajouter les clés étrangères
* [ ] Ajouter les contraintes
* [ ] Ajouter les index
* [ ] Créer les données de test

---

# 4. AUTHENTIFICATION ET SÉCURITÉ

## Système de connexion

* [ ] Créer la page login
* [ ] Créer la page logout
* [ ] Créer le formulaire d’inscription
* [ ] Vérifier les identifiants
* [ ] Gérer les sessions
* [ ] Gérer les tokens JWT (si API)

## Sécurité

* [ ] Hasher les mots de passe
* [ ] Ajouter la validation des formulaires
* [ ] Protéger contre SQL Injection
* [ ] Protéger contre XSS
* [ ] Protéger contre CSRF
* [ ] Ajouter les middlewares de sécurité
* [ ] Vérifier les permissions par rôle

## Gestion des rôles

* [ ] Rôle employé
* [ ] Rôle RH
* [ ] Rôle administrateur
* [ ] Restrictions d’accès
* [ ] Redirections automatiques

---

# 5. MODULE EMPLOYÉ

## Interface employé

* [ ] Dashboard employé
* [ ] Menu de navigation
* [ ] Profil utilisateur
* [ ] Modification du profil
* [ ] Changement de mot de passe

## Gestion des demandes de congé

* [ ] Formulaire de demande
* [ ] Sélection du type de congé
* [ ] Sélection des dates
* [ ] Ajout du motif
* [ ] Vérification des dates
* [ ] Vérification du solde disponible
* [ ] Enregistrement en base

## Historique des demandes

* [ ] Liste des demandes
* [ ] Affichage du statut
* [ ] Affichage des commentaires RH
* [ ] Filtrage par statut
* [ ] Recherche de demandes

## Gestion des soldes

* [ ] Voir le solde restant
* [ ] Voir le nombre de jours utilisés
* [ ] Afficher les différents types de congé

## Gestion des demandes en attente

* [ ] Annuler une demande en attente
* [ ] Modifier une demande avant validation

---

# 6. MODULE RESPONSABLE RH

## Tableau de bord RH

* [ ] Dashboard RH
* [ ] Statistiques rapides
* [ ] Nombre de demandes en attente
* [ ] Nombre de congés validés
* [ ] Nombre de congés refusés

## Gestion des validations

* [ ] Voir toutes les demandes
* [ ] Voir les détails d’une demande
* [ ] Accepter une demande
* [ ] Refuser une demande
* [ ] Ajouter un commentaire
* [ ] Mettre à jour automatiquement le solde

## Gestion avancée

* [ ] Filtrer par département
* [ ] Filtrer par statut
* [ ] Filtrer par employé
* [ ] Trier par date
* [ ] Recherche dynamique

## Consultation des employés

* [ ] Voir la liste des employés
* [ ] Voir le solde de chaque employé
* [ ] Voir l’historique des congés

---

# 7. MODULE ADMINISTRATEUR

## Dashboard administrateur

* [ ] Tableau de bord global
* [ ] Statistiques du mois
* [ ] Graphiques des absences
* [ ] Résumé des demandes

## Gestion des employés

* [ ] Ajouter un employé
* [ ] Modifier un employé
* [ ] Désactiver un employé
* [ ] Réactiver un employé
* [ ] Supprimer un employé

## Gestion des départements

* [ ] Ajouter un département
* [ ] Modifier un département
* [ ] Supprimer un département

## Gestion des types de congés

* [ ] Ajouter un type de congé
* [ ] Modifier un type de congé
* [ ] Supprimer un type de congé

## Gestion des soldes

* [ ] Initialiser les soldes annuels
* [ ] Modifier les soldes
* [ ] Ajouter des jours exceptionnels
* [ ] Réinitialiser les soldes annuels

## Supervision globale

* [ ] Voir toutes les demandes
* [ ] Voir l’historique complet
* [ ] Exporter les données
* [ ] Générer des rapports

---

# 8. FRONTEND / UI UX

## Design général

* [ ] Utiliser template template-conges-rh.html comme modèle


## Pages principales

* [ ] Page connexion
* [ ] Dashboard employé
* [ ] Dashboard RH
* [ ] Dashboard admin
* [ ] Page profil
* [ ] Page demandes
* [ ] Page gestion employés

## Expérience utilisateur

* [ ] Notifications utilisateur
* [ ] Messages d’erreur
* [ ] Messages de succès
* [ ] Loader de chargement
* [ ] Pagination
* [ ] Barre de recherche

---

# 9. BACKEND / API

## API REST

### Authentification

* [ ] POST /login
* [ ] POST /logout
* [ ] POST /register
* [ ] GET /profile

### Employés

* [ ] GET /employees
* [ ] POST /employees
* [ ] PUT /employees/{id}
* [ ] DELETE /employees/{id}

### Demandes de congé

* [ ] GET /leave-requests
* [ ] POST /leave-requests
* [ ] PUT /leave-requests/{id}
* [ ] DELETE /leave-requests/{id}

### Départements

* [ ] GET /departments
* [ ] POST /departments
* [ ] PUT /departments/{id}
* [ ] DELETE /departments/{id}

### Types de congé

* [ ] GET /leave-types
* [ ] POST /leave-types
* [ ] PUT /leave-types/{id}
* [ ] DELETE /leave-types/{id}

## Logique métier

* [ ] Calcul automatique des soldes
* [ ] Vérification des chevauchements
* [ ] Validation des règles métier
* [ ] Gestion des statuts
* [ ] Historisation des actions

---

# 10. DÉPLOIEMENT

## Préparation production

* [ ] Configurer les variables d’environnement
* [ ] Configurer la base de données production
* [ ] Configurer le serveur
* [ ] Configurer le nom de domaine

## Déploiement

* [ ] Déployer le backend
* [ ] Déployer le frontend
* [ ] Déployer la base de données
* [ ] Configurer HTTPS
* [ ] Vérifier la sécurité serveur

## Maintenance

* [ ] Sauvegardes automatiques
* [ ] Logs système
* [ ] Monitoring
* [ ] Gestion des erreurs

# 11. ESTIMATION DES PRIORITÉS

## Priorité haute (obligatoire)

* [ ] Authentification
* [ ] Gestion des rôles
* [ ] Gestion des congés
* [ ] Validation RH
* [ ] Gestion des soldes
* [ ] CRUD employés
* [ ] Base de données

## Priorité moyenne

* [ ] Dashboard avancé
* [ ] Filtres et recherche
* [ ] Responsive design
* [ ] Export des données


