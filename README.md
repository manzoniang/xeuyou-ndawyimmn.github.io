# XEUYOU NDAW-YI — Guide de mise en ligne

## Fichiers du projet
- `index.html`  → Landing page + Inscription / Connexion
- `app.html`    → Plateforme (travailleurs, offres, chat, profil)
- `admin.html`  → Tableau de bord administrateur
- `README.md`   → Ce guide

---

## ÉTAPE 1 — Créer votre projet Firebase (GRATUIT)

1. Allez sur https://console.firebase.google.com
2. Cliquez **"Ajouter un projet"** → Nommez-le `xeuyou-ndaw-yi`
3. Désactivez Google Analytics (pas nécessaire) → Créer

---

## ÉTAPE 2 — Activer Authentication

1. Dans Firebase Console → **Authentication** → **Commencer**
2. Onglet **"Sign-in method"** → Activer **Email/Password**

---

## ÉTAPE 3 — Activer Firestore

1. Dans Firebase Console → **Firestore Database** → **Créer une base de données**
2. Choisir **"Mode test"** (pour la présentation)
3. Région : `eur3` ou `us-central`

### Règles Firestore (copiez-collez dans l'onglet Règles) :
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    match /offres/{offreId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null;
    }
    match /conversations/{convId} {
      allow read, write: if request.auth != null && 
        request.auth.uid in resource.data.participants;
      allow create: if request.auth != null;
      match /messages/{msgId} {
        allow read, write: if request.auth != null;
      }
    }
  }
}
```

---

## ÉTAPE 4 — Récupérer votre config Firebase

1. Firebase Console → ⚙️ **Paramètres du projet** → **Vos applications**
2. Cliquez **"</>  Web"** → Nommez l'app `xeuyou-web`
3. Copiez l'objet `firebaseConfig`

---

## ÉTAPE 5 — Coller la config dans les 3 fichiers

Dans `index.html`, `app.html` ET `admin.html`, remplacez :

```javascript
const firebaseConfig = {
  apiKey: "VOTRE_API_KEY",
  authDomain: "VOTRE_PROJECT.firebaseapp.com",
  projectId: "VOTRE_PROJECT_ID",
  ...
};
```

Par votre vraie configuration copiée depuis Firebase.

---

## ÉTAPE 6 — Créer le compte Admin

1. Firebase Console → **Authentication** → **Ajouter un utilisateur**
2. Email : `admin@xeuyou.sn` (ou ce que vous voulez)
3. Mot de passe : choisissez un mot de passe fort
4. Utilisez ces identifiants pour vous connecter sur `admin.html`

---

## ÉTAPE 7 — Héberger sur Netlify (GRATUIT, 2 minutes)

1. Allez sur https://netlify.com/drop
2. **Glissez-déposez le dossier** contenant les 3 fichiers HTML
3. Netlify vous donne une URL en `xxxxx.netlify.app`
4. Votre site est en ligne ! 🎉

---

## Récapitulatif des pages

| Page | URL | Accès |
|------|-----|-------|
| Landing + Inscription | `/index.html` | Public |
| Plateforme (travailleurs, offres, chat) | `/app.html` | Connecté |
| Tableau de bord admin | `/admin.html` | Admin uniquement |

---

## Ce que voit le jury lors de la démo

1. **Page d'accueil** → Présentation du projet XEUYOU NDAW-YI
2. **Inscription travailleur** → Formulaire → Firebase sauvegarde
3. **Inscription employeur** → Formulaire → Firebase sauvegarde
4. **app.html** → Voir les profils, filtrer, publier une offre, chat
5. **admin.html** → Voir tous les inscrits, stats, exporter CSV

---

Projet académique — XEUYOU NDAW-YI — Main d'œuvre au Sénégal
