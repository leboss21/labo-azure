# Projet guidé 05 : partager des fichiers en toute sécurité
Date : 5 décembre 2026 | Durée : 2h | Source : Microsoft Learn (projets guidés Azure)

## Objectif
Partager un fichier avec une personne externe, sans rendre le stockage public.

## Ce que j'ai fait
- Création d'un groupe de ressources et d'un compte de stockage dédiés
- Création d'un conteneur privé et chargement d'un fichier
- Vérification : accès refusé avec l'URL seule (conteneur privé)
- Génération d'une signature d'accès partagé (SAS) : lecture seule, avec date d'expiration
- Test : fichier accessible avec l'URL SAS, puis plus accessible après expiration
- Nettoyage : groupe de ressources supprimé

## Ce que j'ai retenu
- Conteneur privé par défaut : personne n'y accède sans autorisation
- SAS : accès limité dans le temps et en permissions, sans donner la clé du compte
- Moindre privilège appliqué au partage de fichiers

## Lien avec le soutien N2 : envoyer un fichier à un fournisseur sans ouvrir tout le stockage
## Mots anglais : shared access signature (SAS), expiry, read-only, private container
