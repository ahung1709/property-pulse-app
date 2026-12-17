# Property Pulse

Property Pulse is a full-stack rental property marketplace built with Next.js that allows users to search, browse, bookmark, and manage rental listings. Authenticated users can add properties, upload images, contact property owners, and manage messages through an internal messaging system.

This project demonstrates modern full-stack architecture using Next.js App Router, server actions, OAuth authentication, and MongoDB.

## Table of Contents

- [Live Demo](#-live-demo)
- [Screenshots](#-screenshots)
- [Core Features](#-core-features)
- [Authentication & Authorization](#-authentication--authorization)
- [Application Architecture & Data Flow](#-application-architecture--data-flow)
- [Example Feature Flow: Messaging System](#-example-feature-flow-messaging-system)
- [Tech Stack](#-tech-stack)
- [Getting Started (Local Development)](#-getting-started-local-development)
- [Environment Variables](#️-environment-variables)
- [Deployment](#-deployment)
- [What This Project Demonstrates](#-what-this-project-demonstrates)

---

## 🌐 Live Demo

🔗 https://property-pulse-app-three.vercel.app/

Demo account:
Sign in using Google OAuth

---

## 📸 Screenshots

Screenshots below show key user flows of the application.

### Home Page

![Home Page](./screenshots/home.png)

### Property Detail Page

![Property Detail Page](./screenshots/property-detail.png)

### Add Property

![Add Property Page](./screenshots/add-property.png)

### Messages Page

![Messages Page](./screenshots/messages.png)

---

## 🧩 Core Features

### 🌐 Property Discovery (Public)

- Search and browse listings
- View detailed property pages
- Interactive map integration
- Image gallery with lightbox
- Social sharing

### 🔐 User Account Features (Authenticated)

- Google OAuth authentication
- Add, edit, and delete listings
- Bookmark properties
- Saved properties page
- Messaging system with unread indicator

---

## 🔐 Authentication & Authorization

- Google OAuth via NextAuth
- Session management using SessionProvider
- Protected routes:
  - /properties/add
  - /profile
  - /properties/saved
  - /messages

---

## 🏗 Application Architecture & Data Flow

### Architecture Overview

Property Pulse is built as a full-stack Next.js App Router application where frontend and backend logic coexist within a unified framework.

The system follows a server-centric architecture leveraging Next.js Server Components and Server Actions:

- App Router for routing and layout composition
- Server Actions for backend logic and mutations
- Middleware for route protection
- MongoDB (Atlas) for persistence
- NextAuth (Google OAuth) for authentication

This structure enables secure, server-driven data mutations while keeping the client lightweight and focused on UI rendering.

### Data Modeling Strategy

The application uses a document-based schema design in MongoDB, modeling cross-collection relationships through referenced ObjectIds.

Core Models

- User – authentication data, saved properties, owned listings
- Property – listing details, owner reference, image URLs
- Message – sender, recipient, property reference, read status

Rather than embedding large subdocuments, relationships are handled through references to maintain document flexibility and support independent lifecycles (e.g., messages persist independently of property updates).

All data operations are validated and secured on the server to ensure only authorized users can access or modify information, and all data remains consistent.

### Server Action Flow

All mutations (add, update, delete, bookmark, message) follow a consistent pattern:

1. Establish database connection
2. Validate authenticated session (if required)
3. Execute MongoDB operation via Mongoose
4. Trigger revalidatePath, redirect, or return structured response data

This approach leverages Next.js caching and server-driven navigation to maintain UI consistency without excessive client-side state management.

---

## 🔄 Example Feature Flow: Messaging System

1. User visits property detail page
2. Logged-in user submits contact form
3. Message is saved to database
4. Property owner sees unread message count in navbar
5. Owner can mark as read/unread or delete messages

This flow demonstrates session-based authorization, NoSQL schema design with referenced document relationships, and real-time UI state updates through server actions.

---

## 🛠 Tech Stack

### Frontend

- Next.js 16 (App Router)
- React
- JavaScript
- Tailwind CSS
- React PhotoSwipe Gallery
- React Map GL
- React Geocode
- React Toastify
- React Share
- React Spinners
- React Icons

### Backend

- Next.js Server Actions
- NextAuth.js
- Mongoose
- MongoDB (Atlas)

### Third-Party Services

- Cloudinary (image storage)
- Mapbox + Google Geocoding API (maps)
- Google OAuth (NextAuth)

---

## 🚀 Getting Started (Local Development)

### Prerequisites

- Node.js (v18+ recommended)
- npm (comes with Node.js)

### Setup

Clone the repository:

```bash
git clone https://github.com/ahung1709/property-pulse-app.git
cd property-pulse-app
```

Install dependencies:

```bash
npm install
```

Copy or rename `.example-env` to `.env`, then update the environment variables with the appropriate values for your local development environment. Refer to the [Environment Variables](#️-environment-variables) section below for details.

Start the development server:

```bash
npm run dev
```

App runs at:

```bash
http://localhost:3000
```

### Optional: MongoDB Compass

To view and manage your database with a graphical interface, [download MongoDB Compass](https://www.mongodb.com/try/download/compass) and install it for your operating system. Open Compass, create a new connection, and paste the same MongoDB connection string you set as `MONGODB_URI` in `.env`, then connect. See the [Compass connection guide](https://www.mongodb.com/docs/compass/connect/) for details.

---

## ⚙️ Environment Variables

Create a `.env` file in the project root. The following groups cover the services used by the application.

### Database

Create a MongoDB cluster, for example with [MongoDB Atlas](https://www.mongodb.com/atlas). After the cluster is ready, open **Data Explorer** and [create a database](https://www.mongodb.com/docs/atlas/atlas-ui/databases/) with a name such as `propertypulse`. Atlas asks you to name an initial collection as part of this step; you can use `properties`, which matches this app's Property model. Copy the database name and add it after `.mongodb.net/` in your cluster connection string, before the `?` that starts the connection options. For example, in `mongodb+srv://<username>:<password>@<cluster-address>.mongodb.net/propertypulse?retryWrites=true&w=majority&appName=Cluster0`, `propertypulse` is the database name and `appName=Cluster0` is an optional connection option. If you omit the database name, the MongoDB Node.js driver uses `test` by default. Replace the username, password, and cluster address with your values, and ensure your development machine's IP address is allowed in Atlas network access settings.

**Example:**

```env
MONGODB_URI=<mongodb-connection-string>
```

### Application URLs

Set these to your local app URL for development. For deployment, use the public URL assigned to your app.

**Example:**

```env
NEXT_PUBLIC_DOMAIN=http://localhost:3000
NEXT_PUBLIC_API_DOMAIN=http://localhost:3000/api
```

### Google OAuth and NextAuth

In the [Google Cloud Console](https://console.cloud.google.com/), create OAuth credentials for a web application. Add `http://localhost:3000` as an **Authorized JavaScript origin** and `http://localhost:3000/api/auth/callback/google` as an **Authorized redirect URI** for local development. Add the matching origin and callback URL for your deployed domain. Copy the OAuth client ID and client secret, then paste them into the `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` fields in your `.env` file.

Generate a NextAuth secret by running this command in your terminal, then add its output to `NEXTAUTH_SECRET` in your `.env` file:

```bash
openssl rand -base64 32
```

**Example:**

```env
GOOGLE_CLIENT_ID=<google-oauth-client-id>
GOOGLE_CLIENT_SECRET=<google-oauth-client-secret>
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_URL_INTERNAL=http://localhost:3000
NEXTAUTH_SECRET=<generated-nextauth-secret>
```

### Cloudinary image storage

Create a [Cloudinary](https://cloudinary.com/) account and copy the cloud name, API key, and API secret from the Cloudinary Console.

**Example:**

```env
CLOUDINARY_CLOUD_NAME=<cloudinary-cloud-name>
CLOUDINARY_API_KEY=<cloudinary-api-key>
CLOUDINARY_API_SECRET=<cloudinary-api-secret>
```

### Maps and geocoding

Create a [Mapbox](https://www.mapbox.com/) account and an access token, then copy the token into `NEXT_PUBLIC_MAPBOX_TOKEN` in your `.env` file.

In the [Google Cloud Console](https://console.cloud.google.com/), enable the Geocoding API, create a Google Maps Platform API key, and copy it into `NEXT_PUBLIC_GOOGLE_GEOCODING_API_KEY` in your `.env` file. Restrict the key to the APIs and websites that need it. These `NEXT_PUBLIC_` keys are included in browser code, so do not use unrestricted credentials.

**Example:**

```env
NEXT_PUBLIC_MAPBOX_TOKEN=<mapbox-access-token>
NEXT_PUBLIC_GOOGLE_GEOCODING_API_KEY=<google-geocoding-api-key>
```

### Production Environment Variables

For Vercel, configure the same variables under **Project Settings → Environment Variables**. Replace local URLs with your production domain, and use the appropriate production credentials and callback URLs for Google OAuth. Redeploy after changing environment variables.

---

## 🚀 Deployment

This application is deployed on Vercel. To deploy your own copy:

1. Push the repository to GitHub.
2. Set up and deploy the project on Vercel:
   1. In the [Vercel dashboard](https://vercel.com/dashboard), select **New Project**, then import the GitHub repository. Keep the detected Next.js framework settings and project root.
   2. Add the production service credentials under **Project Settings → Environment Variables**. Follow the [Production Environment Variables](#production-environment-variables) section above. You can configure the domain-specific values after the first deployment.
   3. Select **Deploy**. When the build completes, note the deployment URL.
   4. Update the domain-specific environment variables, including `NEXT_PUBLIC_DOMAIN`, `NEXT_PUBLIC_API_DOMAIN`, `NEXTAUTH_URL`, and `NEXTAUTH_URL_INTERNAL`, with the deployed domain, then redeploy the project so the updated values take effect.
3. Configure Google OAuth in the [Google Cloud Console](https://console.cloud.google.com/):
   1. Add your deployed site's base URL, such as `https://<your-domain>`, to the OAuth client's **Authorized JavaScript origins**. Include `https://` and the domain only, with no path or trailing slash. Then add `https://<your-domain>/api/auth/callback/google` to **Authorized redirect URIs**; this full callback URL must match the deployed domain exactly. After Google signs the user in, it returns them to this URL, where NextAuth completes sign-in and creates the user's session.
   2. In **Google Auth Platform → Audience**, an **External** app allows people with Google accounts outside your Google Workspace organization to sign in. Select **Publish app** to make it available in production. While the app is in Testing, add the accounts you want to use for testing as test users.
4. Confirm that the application loads and Google sign-in works.

Vercel can create deployments automatically for pushes to the connected repository. If you update environment variables, redeploy the project so the new values take effect.

---

## 🎯 What This Project Demonstrates

- Server-driven full-stack architecture with Next.js App Router
- OAuth authentication & protected routes
- Secure session-based authorization
- NoSQL schema modeling with referenced document relationships
- Cloud image storage integration (Cloudinary)
- Third-party API integration (Mapbox, Google APIs)
- Real-world messaging system design
- Responsive, production-ready UI with optimized server/client rendering
