# Flying Nomad Web

The front end for Flying Nomad, a storefront for Ohio State apparel, built with React and TypeScript. The catalog page loads its products from the ASP.NET Core API in [Flying-Nomad-api](https://github.com/JamesPentecost1/Flying-Nomad-api).

A team of three built it in spring 2025 for ACCTMIS 4630, Business Systems Application Development, at Ohio State.

## Tech stack

React 18 · TypeScript · React Router · Axios · Jest and React Testing Library

## Run it

Requires Node.js. Start the API first so the catalog page has products to show.

```bash
git clone https://github.com/JamesPentecost1/Flying-Nomad-web.git
cd Flying-Nomad-web
npm install
cd frontend
npm install
npm start
```

Then open http://localhost:3000. Both installs are needed because Axios is listed in the top-level `package.json`.

Run the tests from the `frontend` folder:

```bash
npm test
```

## Pages

| Route | What it shows |
| --- | --- |
| `/catalog` | Products loaded from the API |
| `/orders` | Order list, using sample data |
| `/order/:id` | One order, using sample data |
| `/payment` | Payment step mockup |

## What I built

- The React and TypeScript project setup
- The catalog page's connection to the API
- The tests for the main app
- Merging the team's feature branches and resolving conflicts

My teammates built the navigation, the original catalog page, and the orders and payment pages.

## Limits

This is a class project. Orders are not connected to the API yet, and the payment page does not take payments.
