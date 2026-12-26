# Inspo Fashion Commerce Platform

Full-stack Inspo Fashion project that combines a customer storefront, a product management console, and Supabase data.

The root Vite project contains the storefront. The [admin directory](admin/) contains a separate Next.js app for store operations. Supabase provides the data layer.

## Run locally

Start the storefront in the repository root:

```sh
npm ci
npm run dev
```

Start the admin app from a separate terminal:

```sh
cd admin
npm install
npm run dev -- --port 3001
```
