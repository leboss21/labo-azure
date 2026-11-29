# Projet guidé 04 : configurer l'accès aux nouveaux employés (Entra ID et RBAC)
Date : 29 novembre 2026 | Durée : 1h30| Source : Microsoft Learn (projets guidés Azure)

## Objectif
Donner aux nouveaux employés les accès Azure nécessaires, selon le moindre privilège.

## Ce que j'ai fait
- Création des comptes des nouveaux employés dans Microsoft Entra ID
- Création d'un groupe de sécurité et ajout des employés comme membres
- Attribution d'un rôle RBAC au groupe, sur un groupe de ressources dédié
- Vérification des accès (onglet « Vérifier l'accès » du contrôle d'accès IAM)
- Nettoyage : attribution de rôle, utilisateurs, groupe et groupe de ressources supprimés

## Ce que j'ai retenu
- Attribuer les rôles à un groupe plutôt qu'à chaque personne : plus simple à gérer
- Moindre privilège : le bon rôle, sur la plus petite étendue possible
- Même logique que mon labo AD : utilisateurs → groupes → droits

## Lien avec le soutien N2 : arrivée d'un employé, demande d'accès à un projet
## Mots anglais : onboarding, security group, role assignment, scope, least privilege
