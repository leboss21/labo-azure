# Projet guidé 03 : point de terminaison web avec Azure Functions
Date : 29 novembre 2026 | Durée : 2h | Source : Microsoft Learn (projets guidés Azure)

## Objectif
Créer une fonction HTTP sans serveur, la publier et suivre ses appels.

## Ce que j'ai fait
- Application de fonction (plan Consommation, Windows) dans rg-gp-functions-endpoint
- Fonction à déclencheur HTTP créée et publiée depuis Cloud Shell (func publish)
- Test du point de terminaison dans le navigateur
- Suivi des appels dans Application Insights (requêtes KQL sur requests et traces)

## Problèmes rencontrés et dépannage
- « Consommation flexible » non pris en charge par l'essai gratuit → plan Consommation
- SubscriptionIsOverQuotaForSku (quota Y1 = 0 dans Canada Central) → autre région
- AzureWebJobsStorage manquant → compte de stockage créé et chaîne de connexion
  ajoutée aux paramètres de l'application (Azure CLI)

## Ce que j'ai retenu : sans serveur, déclenché par un événement, payé à l'exécution
## Mots anglais : serverless, HTTP trigger, app settings, quota, KQL
