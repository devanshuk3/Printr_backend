# Printr

Printr is a file printing application that lets people upload documents and find nearby print vendors. Users can choose printing options, send a print request, complete a payment, and track the request from a mobile app.

The repository contains two main parts. The **backend** handles accounts, documents, payments, print vendors, and file storage. The **mobile app** gives users a simple way to sign in, upload files, choose print settings, and view their orders.

## Getting Started

Install the required packages in both folders:

```bash
cd backend
npm install

cd ../mobile-app
npm install
```

Start the backend and mobile app in separate terminals:

```bash
cd backend
npm start
```

```bash
cd mobile-app
npm start
```

The app may require database, file storage, email, and sign-in settings. These values are normally stored in environment files for local setup and are not included in this repository.
