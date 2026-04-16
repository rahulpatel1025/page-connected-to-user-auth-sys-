
# Aventra EdTech (OAuth 2.0 Client)

A modern frontend web application built to demonstrate secure identity consumption in a microservice architecture. This application relies on a custom Unified Identity Provider for authentication, completely abstracting the login and database logic away from the client.

## 🚀 Features

* **Seamless SSO Integration:** Redirects unauthenticated users to a central Identity Server for secure login.
* **Background Token Exchange:** securely trades one-time authorization codes for JWTs via Next.js backend API routes.
* **XSS-Proof Sessions:** Stores the resulting JSON Web Token inside a secure, `HTTP-Only` cookie, making it invisible to malicious client-side JavaScript.
* **Protected Server Components:** Utilizes Next.js App Router capabilities to decode sessions on the server and strictly protect the `/dashboard` route.

## 🛠️ Tech Stack

* **Framework:** Next.js (App Router)
* **Styling:** Tailwind CSS
* **Language:** TypeScript
* **Architecture:** Microservice Client (Consumer)

## 🚦 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/rahulpatel1025/aventra-client.git](https://github.com/rahulpatel1025/aventra-client.git)
