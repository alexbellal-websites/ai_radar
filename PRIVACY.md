# Politique de Confidentialité - AI Radar

**Dernière mise à jour : 15 janvier 2025**

## En bref

AI Radar ne collecte aucune donnée personnelle. Tous les votes sont anonymes et utilisent un système de fingerprint hashé qui ne peut pas vous identifier.

## 1. Introduction

AI Radar ("nous", "notre", "l'extension") respecte votre vie privée. Cette politique de confidentialité explique comment nous collectons, utilisons et protégeons vos données lorsque vous utilisez notre extension Chrome.

## 2. Données collectées

### ⚠️ Nous ne collectons AUCUNE donnée personnelle identifiable.

### 2.1 Données anonymes collectées

L'extension collecte uniquement les données suivantes, toutes anonymisées :

- **Fingerprint anonyme** : Un identifiant unique généré localement à partir de :
  - User-Agent du navigateur (anonymisé)
  - Résolution d'écran
  - Fuseau horaire
  - ID local unique stocké dans votre navigateur
  
  Ce fingerprint est hashé avec SHA-256 et ne peut pas être utilisé pour vous identifier personnellement.

- **Votes** : Vos choix de vote ("IA" ou "pas IA") associés uniquement au fingerprint anonyme
- **Identifiants de contenu** : Identifiants techniques du contenu voté (URL d'image, ID vidéo, hash de texte)

### 2.2 Données NON collectées

Nous ne collectons **PAS** :
- Votre adresse IP
- Votre nom ou email
- Votre localisation précise
- Votre historique de navigation
- Des cookies de tracking
- Toute autre donnée personnelle

## 3. Utilisation des données

Les données collectées sont utilisées uniquement pour :
- Compter les votes sur le contenu
- Empêcher le vote multiple (anti-spam)
- Calculer les statistiques agrégées de consensus
- Déterminer si un contenu doit être flouté selon le seuil de consensus

## 4. Stockage des données

Les données sont stockées dans **Supabase**, un service d'hébergement de base de données conforme au RGPD. Les données sont stockées de manière sécurisée et chiffrée.

**Localement** : Un ID utilisateur unique est stocké dans le stockage local de Chrome (chrome.storage.local) et reste sur votre appareil. Vous pouvez le supprimer à tout moment via les paramètres de Chrome.

## 5. Partage des données

Nous ne vendons, ne louons, ni ne partageons vos données avec des tiers. Les données sont utilisées uniquement pour le fonctionnement de l'extension et le calcul des statistiques de consensus communautaire.

## 6. Vos droits

Conformément au RGPD, vous avez le droit de :
- **Accès** : Demander quelles données sont stockées (via votre fingerprint)
- **Suppression** : Demander la suppression de vos votes
- **Portabilité** : Obtenir une copie de vos données
- **Opposition** : Vous opposer au traitement de vos données

**Note** : Comme nous n'avons pas de moyen de vous identifier personnellement, vous devrez nous fournir votre fingerprint pour exercer ces droits. Vous pouvez trouver votre fingerprint dans les outils de développement de Chrome (chrome.storage.local).

## 7. Sécurité

Nous mettons en œuvre des mesures de sécurité appropriées pour protéger vos données :
- Chiffrement des données en transit (HTTPS)
- Hashage SHA-256 des fingerprints
- Stockage sécurisé dans Supabase
- Aucune transmission de données personnelles
- Politiques de sécurité au niveau de la base de données (RLS)

## 8. Cookies et technologies similaires

L'extension n'utilise **pas de cookies** ni de technologies de tracking similaires.

## 9. Données des mineurs

AI Radar ne collecte pas sciemment de données de mineurs. Si vous avez moins de 16 ans, veuillez obtenir l'autorisation de vos parents avant d'utiliser l'extension.

## 10. Modifications de cette politique

Nous pouvons mettre à jour cette politique de confidentialité occasionnellement. La date de dernière mise à jour est indiquée en haut de cette page. Nous vous encourageons à consulter régulièrement cette page pour rester informé.

## 11. Contact

Pour toute question concernant cette politique de confidentialité ou pour exercer vos droits, contactez-nous :

- **GitHub** : [Ouvrir une issue](https://github.com/[VOTRE-USERNAME]/ai-radar)
- **Email** : [VOTRE-EMAIL]

## 12. Conformité

Cette extension est conforme au :
- Règlement Général sur la Protection des Données (RGPD - UE)
- California Consumer Privacy Act (CCPA - USA)
- Politiques du Chrome Web Store

---

**En utilisant AI Radar, vous acceptez cette politique de confidentialité.**

Si vous n'acceptez pas cette politique, veuillez ne pas utiliser l'extension.

