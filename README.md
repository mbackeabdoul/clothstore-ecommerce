# ClothStore — Boutique e-commerce (Next.js)

Application e-commerce de vente de vêtements développée avec **Next.js 15** lors de mon stage chez **Volkeno (Dakar)**, couvrant le parcours complet du catalogue jusqu'au paiement et à l'administration.

## Fonctionnalités

- **Catalogue & fiches produits** : accueil, nouveautés (`app/new`), liste produits (`app/products`) et détails (`app/details`).
- **Parcours d'achat complet** : favoris (`app/favoris`), panier (`app/cart`, `app/shopping-bag`) et passage de commande (`app/checkout`).
- **Authentification & espace admin** : routes protégées (`app/(auth)`), décodage JWT (`jwt-decode`) et tableau de bord d'administration (`app/admin`).

## Stack technique

- **Framework** : Next.js 15 (App Router), React 19
- **Styles & UI** : Styled Components, Lucide React, React Icons, React Hot Toast
- **Requêtes** : Axios, `jwt-decode`

## Installation locale

```bash
git clone https://github.com/mbackeabdoul/clothstore-ecommerce.git
cd clothstore-ecommerce
npm install
npm run dev
```

Application accessible sur `http://localhost:3000`.

## Scripts

```bash
npm run dev     # Serveur Next.js avec Turbopack
npm run build   # Build de production
npm run start   # Serveur de production
npm run lint    # Vérification ESLint
```

## Auteur

**Abdoul Khoudoss Mbacké** — [Portfolio](https://abdoulkhoudoss.netlify.app) · [LinkedIn](https://www.linkedin.com/in/abdou-khoudoss-mbacke-bb7746185/)
