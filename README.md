# Laboratoire AZ-900 – Microsoft Azure Fundamentals

**AYIH Uriel Nathan** – Technicien en soutien informatique (N1-N2), Montréal

✅ **Microsoft Certified: Azure Fundamentals (AZ-900)** – réussi le 8 décembre 2026

Ce dépôt documente ma préparation à l'AZ-900 : 12 séances d'apprentissage et 8 projets guidés réalisés dans un vrai abonnement Azure.
Chaque journal présente l'objectif de la séance, ce que j'ai fait, ce que j'ai retenu et, quand il y en a eu, les problèmes rencontrés et leur solution.

## Résultats

| Étape | Résultat |
|---|---|
| Parcours Microsoft Learn | 3 parcours terminés (concepts du cloud, architecture et services, gestion et gouvernance) |
| Projets guidés | 8 projets réalisés dans le portail Azure |
| Évaluations d'entraînement Microsoft | 82 %, puis 92 % et 92 % |
| Examen AZ-900 | ✅ Réussi le 8 décembre 2026 |

## Journaux des séances

| Jour | Thème | Pratique dans Azure |
|---|---|---|
| [01](azure/jour-01.md) | Le cloud computing | — |
| [02](azure/jour-02.md) | Avantages et types de services cloud | — |
| [03](azure/jour-03.md) | Architecture d'Azure : régions, zones, hiérarchie | — |
| [04](azure/jour-04.md) | Services de calcul | — |
| [05](azure/jour-05.md) | Réseau Azure | Compte Azure, budget avec alertes, groupe de ressources |
| [06](azure/jour-06.md) | Stockage Azure | Compte de stockage, conteneur, niveaux d'accès |
| [07](azure/jour-07.md) | Identité, accès et sécurité | Utilisateur Entra ID, rôle RBAC Lecteur |
| [08](azure/jour-08.md) | Gestion des coûts | Calculatrice de prix, analyse des coûts |
| [09](azure/jour-09.md) | Gouvernance et conformité | Verrou de ressource, Azure Policy (emplacements autorisés) |
| [10](azure/jour-10.md) | Outils de gestion et de déploiement | Cloud Shell, Azure CLI, Azure PowerShell |
| [11](azure/jour-11.md) | Outils de surveillance | Advisor, Service Health, journal d'activité |
| [12](azure/jour-12-examen.md) | Examen AZ-900 | ✅ Réussi |

## Projets guidés (Microsoft Learn)

| # | Projet | Services utilisés |
|---|---|---|
| [01](projets/projet-01.md) | Déployer un site web statique | Stockage Blob |
| [02](projets/projet-02.md) | Organiser et protéger les ressources | Étiquettes, verrous |
| [03](projets/projet-03.md) | Point de terminaison web sans serveur | Azure Functions, Application Insights, Azure CLI |
| [04](projets/projet-04.md) | Configurer l'accès des nouveaux employés | Microsoft Entra ID, RBAC |
| [05](projets/projet-05.md) | Partager des fichiers en toute sécurité | Stockage, signature d'accès partagé (SAS) |
| [06](projets/projet-06.md) | Garde-fous de coût | Budgets, Azure Policy, Cost Management |
| [07](projets/projet-07.md) | Alertes de surveillance | Service Health, journal d'activité, groupes d'actions |
| [08](projets/projet-08.md) | Gérer des ressources en ligne de commande | Cloud Shell, Azure CLI |

## Exemples de dépannage

- **Projet 03 :** plan d'hébergement refusé par l'abonnement d'essai, quota à zéro dans une région (`SubscriptionIsOverQuotaForSku`), puis paramètre `AzureWebJobsStorage` manquant. J'ai lu chaque message d'erreur, identifié la cause et corrigé le problème avec Azure CLI.
- **Jour 09 :** un verrou « Supprimer » sur un groupe de ressources bloquait aussi la suppression d'une attribution Azure Policy. Leçon : retirer le verrou en premier lors du nettoyage.

## Bonnes pratiques appliquées

- Un groupe de ressources par exercice, supprimé à la fin de chaque séance
- Budget de 10 $ avec alertes et limite de dépense conservée : aucun frais imprévu
- Moindre privilège pour les accès (rôles RBAC sur la plus petite étendue)

## Compétences pratiquées

Microsoft Azure (portail, Cloud Shell) · Azure CLI · Azure PowerShell · Microsoft Entra ID · RBAC · Stockage Azure · Azure Functions · Azure Policy · Verrous et étiquettes · Cost Management · Azure Monitor · Service Health · Git et GitHub

## Organisation du dépôt

```
├── README.md      ← ce fichier
├── journal/         ← journaux des 12 séance et des 8 projets guidés
```

## Suite de mon parcours

- 🔄 **MD-102 – Microsoft 365 Endpoint Administrator** (Intune), en préparation
- ⏳ **AZ-104 – Microsoft Azure Administrator**
