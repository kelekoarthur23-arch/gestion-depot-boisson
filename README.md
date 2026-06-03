# Gestion Dépôt de Boissons — KELEKO & FILS

Application web de **gestion de stocks et de comptabilité** pour un dépôt de boissons en gros.

- 💾 Données stockées dans **Firebase Firestore** (temps réel, synchronisées sur tous les appareils)
- 🔐 Connexion par **Firebase Authentication** (email + mot de passe, un seul compte partagé)
- 🌍 Hébergeable gratuitement sur **GitHub Pages** (que des fichiers statiques)
- 💰 Toutes les valeurs en **Francs CFA (FCFA)**
- 📱 Interface en **français**, responsive (PC + téléphone)

---

## 📁 Contenu du projet

| Fichier | Rôle |
|--------|------|
| `index.html` | L'application complète (interface + logique) |
| `firebase-config.js` | Vos clés Firebase (à renseigner — voir étape 4) |
| `README.md` | Ce guide |

---

## 🚀 Mise en route — pas à pas

### Étape 1 — Créer un projet Firebase

1. Allez sur **https://console.firebase.google.com/**
2. Cliquez sur **« Ajouter un projet »** (ou *Add project*).
3. Donnez un nom (ex. `depot-keleko`) puis validez. Vous pouvez **désactiver Google Analytics** (non nécessaire).
4. Attendez la création puis cliquez sur **Continuer**.

### Étape 2 — Activer l'authentification (email + mot de passe)

1. Dans le menu de gauche : **Compilation → Authentication** (ou *Build → Authentication*).
2. Cliquez sur **« Commencer »**.
3. Onglet **Sign-in method** → activez **« Adresse e-mail/Mot de passe »** → **Enregistrer**.
4. Onglet **Users** → **« Ajouter un utilisateur »** :
   - Email : par exemple `keleko@depot.com`
   - Mot de passe : choisissez un mot de passe solide
   - **C'est ce compte unique que le propriétaire ET sa femme utiliseront.**

> ⚠️ L'application ne propose pas de création de compte : créez le compte **ici, dans la console**.

### Étape 3 — Activer la base de données Firestore

1. Menu de gauche : **Compilation → Firestore Database**.
2. Cliquez sur **« Créer une base de données »**.
3. Choisissez **« Démarrer en mode production »** puis sélectionnez une **localisation** proche (ex. `eur3` ou `nam5`). Validez.
4. Une fois créée, ouvrez l'onglet **« Règles »** (*Rules*) et **remplacez** le contenu par ceci, puis **Publier** :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Seul un utilisateur connecté peut lire et écrire
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

> Ces règles garantissent que **seul votre compte connecté** peut accéder aux données.

### Étape 4 — Récupérer et coller vos clés Firebase

1. En haut à gauche, cliquez sur la **roue dentée ⚙️ → Paramètres du projet**.
2. Descendez jusqu'à **« Vos applications »** → cliquez sur l'icône **`</>` (Web)**.
3. Donnez un surnom (ex. `app-depot`), **ne cochez pas** « Firebase Hosting », puis **Enregistrer**.
4. Firebase affiche un objet `firebaseConfig = { ... }`. **Copiez les valeurs** affichées.
5. Ouvrez le fichier **`firebase-config.js`** de ce projet et **collez vos valeurs** à la place des `VOTRE_...` (voir le commentaire dans le fichier).

Exemple de ce que vous obtiendrez :

```js
const firebaseConfig = {
  apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain: "depot-keleko.firebaseapp.com",
  projectId: "depot-keleko",
  storageBucket: "depot-keleko.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890"
};
```

### Étape 5 — Tester en local (facultatif)

Ouvrez simplement le fichier `index.html` dans votre navigateur (double-clic).
Connectez-vous avec l'email et le mot de passe créés à l'étape 2.

> Si la connexion échoue avec « domaine non autorisé » : dans **Authentication → Settings → Authorized domains**, ajoutez `localhost` et le domaine GitHub Pages (étape 6).

---

## 🌐 Déploiement sur GitHub Pages

1. Créez un compte sur **https://github.com** (si vous n'en avez pas).
2. Cliquez sur **« New repository »** :
   - Nom : par exemple `depot-keleko`
   - Visibilité : **Public** (obligatoire pour GitHub Pages gratuit)
   - Créez le dépôt.
3. **Téléversez les 3 fichiers** (`index.html`, `firebase-config.js`, `README.md`) :
   - Bouton **« Add file → Upload files »**, glissez les fichiers, puis **« Commit changes »**.
4. Allez dans **Settings → Pages** :
   - **Source** : `Deploy from a branch`
   - **Branch** : `main` / dossier `/ (root)` → **Save**.
5. Patientez 1 à 2 minutes. GitHub affiche l'adresse publique, du type :
   **`https://VOTRE-NOM.github.io/depot-keleko/`**
6. **Important** : retournez dans Firebase → **Authentication → Settings → Authorized domains** et ajoutez votre domaine `VOTRE-NOM.github.io`.

✅ Vous pouvez maintenant ouvrir cette adresse depuis le **PC à la maison** ou le **téléphone** : les données sont synchronisées en temps réel.

---

## 🧭 Utilisation rapide

- **Tableau de bord** : stock critique, CA du mois, bénéfice, tournées en cours, salaires à payer.
- **Stocks** : catalogue des boissons, réapprovisionnement (camion/canter), alertes de rupture.
- **Ventes** :
  - *Charger un véhicule* (départ matin) → le stock du dépôt est débité.
  - *Saisir le retour* (soir) → invendus réintégrés, calcul des ventes et encaissement.
  - *Vente directe au dépôt*.
- **Livreurs** : gestion des livreurs + **paie 2 % par quinzaine** (1–15 et 16–fin de mois).
- **Dépenses** : dépenses générales + dépenses des véhicules (livraison & ravitaillement). Les salaires payés s'y ajoutent automatiquement.
- **Véhicules** : suivi des dépenses par véhicule.
- **Rapports** : bilan mensuel / quinzaine / annuel, graphiques et **impression / PDF**.

---

## 🔒 Sécurité & sauvegarde

- L'accès est protégé par mot de passe (Firebase Auth).
- Les données vivent dans le cloud Firestore (sauvegarde automatique Google).
- Ne partagez pas le mot de passe en dehors du couple propriétaire.

## ❓ Dépannage

| Problème | Solution |
|---------|----------|
| « Configuration Firebase manquante » | Vous n'avez pas collé vos clés dans `firebase-config.js` (étape 4). |
| Connexion impossible | Vérifiez email/mot de passe (étape 2) et le domaine autorisé (étape 6). |
| Données qui ne s'affichent pas | Vérifiez les **règles Firestore** (étape 3) et votre connexion internet. |

---

*Application sur mesure — Dépôt KELEKO & FILS.*
