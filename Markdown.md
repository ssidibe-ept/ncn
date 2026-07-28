# Modélisation Domain-Driven Design (DDD) — Projet FoncierSûr

## 1. Définition du Domaine principal

#Domaine
 Fonciers 

**Vision du Domaine :** Numériser, sécuriser et certifier de manière immuable le cycle de vie des parcelles foncières afin de supprimer la fraude (doubles ventes, falsifications) en s'appuyant sur la technologie blockchain privée Hyperledger Fabric.

---

## 2. Liste des Sous-domaines

#SousDomaines
* **Gestion des Parcelles & Géospatiale**
* **Certification Immuable & Registre Blockchain**
* **Gestion des Documents & Empreintes Numériques**
* **Gestion des Utilisateurs**
* **Notification**

---

## 3. Classification des Sous-domaines

#ClassificationSousDomaines

| Sous-domaine | Type | Justification |
| :--- | :--- | :--- |
| **Gestion des Parcelles & Géospatiale** | **Core Domain** | Cœur de valeur : gestion du cycle de vie des terrains et contrôle géospatial anti-chevauchement GPS. |
| **Certification Immuable & Blockchain** | **Core Domain** | Innovation clé : garantie d'immuabilité (Smart Contracts, signatures notariées, registre). |
| **Gestion des Documents & Empreintes** | **Support Domain** | Support essentiel : calcul des empreintes SHA-256 et stockage des actes officiels. |
| **Authentification & KYC** | **Generic Domain** | Fonctionnalité générique : gestion des comptes, sécurité JWT et contrôle des accès. |
| **Notification & Alertes** | **Generic Domain** | Service générique : envoi de courriels, SMS et notifications internes. |

---

## 4. Définition des Bounded Contexts (Contextes Délimités)

#BoundedContexts

### 1. Bounded Context : `ParcelManagementContext`
* **Sous-domaine :** Gestion des Parcelles & Géospatiale (Core)
* **Entités :**
  * `Parcel` (ID, CadastralID, Surface, LandType, GeometryGPS, Status)
  * `Reservation` (ID, ClientID, ReservedAt, ExpiresAt, Status)
  * `MutationRequest` (ID, SellerID, BuyerID, NotaireID, Status)
* **Agrégats :**
  * **`ParcelAggregate`** (Racine : `Parcel` — englobe `Reservation` et `MutationRequest` pour garantir qu'une parcelle ne peut être réservée ou transférée que si son statut le permet).
* **Services du Domaine :**
  * `GeospatialValidationService` : Vérifie la cohérence des coordonnées GPS et teste le non-chevauchement spatial.
  * `ReservationDomainService` : Gère le verrouillage temporaire de 72 heures.

### 2. Bounded Context : `BlockchainRegistryContext`
* **Sous-domaine :** Certification Immuable & Registre Blockchain (Core)
* **Entités :**
  * `LedgerRecord` (TxID, CadastralID, DocumentHash, Timestamp, NotaireSignature)
  * `NotaireSignature` (NotaireID, SignatureHash, SignedAt)
* **Agrégats :**
  * **`BlockchainParcelStateAggregate`** (Racine : `LedgerRecord` — représente l'état immuable certifié sur le registre Hyperledger Fabric).
* **Services du Domaine :**
  * `ChaincodeExecutionService` : Interagit avec le Smart Contract (TypeScript/JS) pour appliquer les règles de sécurité.
  * `NotarialValidationService` : Valide la signature cryptographique du notaire avant la mise à disposition finale du titre.

### 3. Bounded Context : `DocumentManagementContext`
* **Sous-domaine :** Gestion des Documents & Empreintes (Support)
* **Entités :**
  * `Document` (ID, ParcelID, DocumentType, StoragePath, SHA256Hash)
  * `Certificate` (ID, ParcelID, QRCodeData, GeneratedAt)
* **Agrégats :**
  * **`DocumentAggregate`** (Racine : `Document` — garantit l'unicité du hash SHA-256 pour éviter la réutilisation d'un même fichier PDF).
* **Services du Domaine :**
  * `DocumentHashingService` : Calcule l'empreinte cryptographique SHA-256 du PDF téléversé.
  * `QRCodeGeneratorService` : Génère le QR Code unique figurant sur le certificat de propriété.

### 4. Bounded Context : `Gestion des Utilisateurs`
* **Sous-domaine :** Authentification, Utilisateurs & KYC (Generic)
* **Entités :**
  * **`User`** (ID, Email, PasswordHash, FullName, Status, validateBy:User)
  * **`Role`** (ID, RoleName) ReviewedBy)
  * **`Droit`** (ID, RoleName) ReviewedBy)
  * **`DemandeInscription`** : (email:string, prenom:string, nom:string, roles:string[])
* **Agrégats :**
  * **`UserRole`** (id:number, user:User, role:Role, notAfter:Date, notBefore:Date)
  * **`UserDroit`** (id:number, user:User, droit:Droit, notAfter:Date, notBefore:Date).
* **Services du Domaine :**
  * `Inscription` : demande inscription,envoie code validation email, verif code validation email

  ### 4. Bounded Context : `AAA - Athentification - Authorization and Accounting`
* **Sous-domaine :** Authentification, Utilisateurs & KYC (Generic)
* **Entités :**
  * `User` (ID, Email, PasswordHash, FullName, Status)
  * `Role` (ID, RoleName)
  * `ValidationdAgrément` (ID, UserID, DocumentType, DocumentUrl, Status, ReviewedBy)
* **Agrégats :**
  * **`UserAggregate`** (Racine : `User` — englobe ses `Role`s et ses demandes d'agrément `ValidationdAgrément`).
* **Services du Domaine :**
  * `ValidationService` : Gère le flux de validation des agréments des Maires et Promoteurs par l'administrateur.
  * `AuthenticationService` : Délivre et vérifie les jetons de sécurité JWT.

