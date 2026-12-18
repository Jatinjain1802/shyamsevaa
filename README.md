# Shyam Sevaa

Full-stack puja services project with a React frontend, Express backend and MySQL database.

## Technology

React 19, Vite, Tailwind CSS, i18next, Express 5, MySQL, Socket.IO, Razorpay and Panchang utilities (as declared in the package manifests).

## Local development

Prepare a local MySQL database and configure environment variables using the deployment guide. In separate terminals:

```bash
cd server
npm install
npm run dev
```

```bash
cd client
npm install
npm run dev
```

Use `npm run build` in the client for a production bundle. Keep credentials private and use a sanitized database schema for local development.

## Project documentation

- [Deployment guide](deploy.md)
- [Redesign learning guide](REDESIGN_LEARNING_GUIDE.md)
- [Payment gateway onboarding](payment_gatewayonboard.md)
- [WhatsApp integration notes](whatsapp.md)

The repository also includes a SQL file and HTML design references. Runtime behavior and live deployment have not been tested.
