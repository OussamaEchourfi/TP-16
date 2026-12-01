# TP 16 : Projet React avec GraphQL et Apollo Client

Application web **Gestion des Comptes Bancaires** développée avec **React**, **Apollo Client**, **GraphQL** et **Tailwind CSS**.

## Aperçu de l'application

![Aperçu de l'application Gestion des Comptes Bancaires](./CAP/1.png)

## Fonctionnalités

- **Gestion des comptes bancaires :**
  - Création d'un compte (`COURANT` ou `EPARGNE`) avec un solde initial (`CreateCompte`).
  - Affichage de la liste des comptes avec identifiant, type, solde en `MAD` et date de création (`CompteList`).
- **Gestion des transactions financières :**
  - Ajout de transactions de type **Dépôt** (`DEPOT`) ou **Retrait** (`RETRAIT`) associées à un compte (`TransactionForm`).
  - Affichage de l'historique des transactions avec montant, compte concerné, date et badge de type (`TransactionList`).
- **Communication GraphQL avec Apollo Client :**
  - Requêtes (`GetAllComptes`, `GetAllTransactions`, etc.) et mutations (`SaveCompte`, `AddTransaction`, etc.) définies dans `src/graphql/`.
  - Fallback automatique en mémoire (`mockLink` dans `src/apollo/client.js`) si le serveur GraphQL (`http://localhost:8082/graphql`) n'est pas démarré.

## Structure du projet

```text
src/
├── apollo/
│   └── client.js             # Configuration ApolloClient, HttpLink et fallback mock
├── components/
│   ├── CompteList.jsx        # Liste des comptes bancaires
│   ├── CreateCompte.jsx      # Formulaire de création de compte
│   ├── TransactionForm.jsx   # Formulaire d'ajout de transaction
│   └── TransactionList.jsx   # Historique des transactions
├── graphql/
│   ├── interfaces.js         # Structures JSDoc / modèles
│   ├── mutations.js          # Mutations GraphQL (SaveCompte, DeleteCompte, AddTransaction)
│   ├── queries.js            # Requêtes GraphQL (GetAllComptes, GetAllTransactions, ...)
│   └── types.js              # Énumérations TypeCompte et TypeTransaction
├── App.js                    # Composant principal avec ApolloProvider
└── index.js                  # Point d'entrée React
```

## Prérequis

- **Node.js** (version 16 ou supérieure) et **npm**
- Optionnel : un serveur GraphQL actif sur `http://localhost:8082/graphql` (ou configuré via `REACT_APP_GRAPHQL_URI`)

## Installation et exécution

1. Se placer dans le dossier du projet :
   ```powershell
   cd D:\DGSI\JEE\CR2\TP16_LAB16\TP16
   ```

2. Installer les dépendances :
   ```powershell
   npm install
   ```
   *(En cas de conflit de peer dependencies, utilisez `npm install --legacy-peer-deps`.)*

3. Lancer l'application en mode développement :
   ```powershell
   npm start
   ```

4. Ouvrir [http://localhost:3000](http://localhost:3000) dans votre navigateur.

## Scripts disponibles

- `npm start` : démarre le serveur de développement sur `http://localhost:3000`.
- `npm run build` : génère le build de production dans `build/`.
- `npm test` : lance la suite de tests.
