# 🌐 Intexample — ITML v0.1 Demo App

**Intexample** is a complete example application created with the new **Intent-Driven Software** paradigm.  
It demonstrates how, from `.itml` files, you can build a complete **full-stack** app (auth, dashboard, chat, profile, notifications, multi-language) without writing imperative code.

---

## 🧩 Features

- 🔐 **Authentication** (login, signup, email verification, logout)
- 🏠 **Dashboard** with welcome and user list
- 💬 **Real-time chat** (sockets + push notifications)
- 🤖 **IntentBot** (AI assistant using GPT via OpenAI API)
- 👤 **Editable user profile**
- 🔔 **Notifications**, 🔒 **Security** (password change)
- ⚙️ **Preferences** (language, country, currency)
- 🌍 **Multi-language**
- 📦 **Automatic persistence** in managed or external DB
- 🧱 **Direct rendering to HTML/CSS/JS** without frameworks

---

## 🗂️ Structure

```
itml-intexample/
├─ itpkg.json
├─ project.app.itml
├─ policies/
├─ schemas/
├─ layouts/
├─ components/
├─ intents/
│  ├─ auth/
│  ├─ users/
│  ├─ chat/
│  ├─ profile/
│  ├─ notifications/
│  ├─ preferences/
│  └─ security/
└─ tests/
```

---

## ⚙️ Requirements

- **intent CLI** installed  
  ```bash
  brew install intent
  ```
- Connection to an **Intent Registry** (local or remote)
- Secrets configured:
  ```bash
  intent secrets set DB_URL=postgres://...
  intent secrets set OPENAI_API_KEY=sk-...
  intent secrets set SMTP_API_KEY=...
  ```

---

## 🚀 Local Usage

```bash
git clone https://github.com/your-org/itml-intexample
cd itml-intexample

intent run project.app.itml
```

A local server will open with:
- `/` → public/private dashboard based on session  
- `/login` and `/signup` → authentication flow  
- `/profile`, `/preferences`, `/notifications` → account panel  
- Real-time chat with other users or with **IntentBot**

---

## 🧰 Publishing Pipeline (CI/CD)

File: `.ci/publish.yml`

```yaml
name: Publish ITML Package

on:
  push:
    branches: [ main ]
    tags: [ 'v*.*.*' ]

jobs:
  build-and-publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install intent CLI
        run: brew install intent
      - name: Validate ITML
        run: intent test
      - name: Package
        run: intent package
      - name: Publish
        env:
          INTENT_TOKEN: ${{ secrets.INTENT_TOKEN }}
        run: intent publish --tag latest
```

> This pipeline:
> - Validates your project  
> - Packages the `.itpkg`  
> - Automatically publishes it to the Registry with your account token

---

## 🧱 Database

- Local: Temporary SQLite (for tests only)
- Production: PostgreSQL managed by the Registry or external

The `schemas/*.itml` files define the data structure.  
Automatic migrations run when publishing new versions.

---

## 💬 Chat and OpenAI

- Uses the app owner's `OPENAI_API_KEY` for `IntentBot`
- Real-time events through sockets
- Push notifications and email through secure policies

---

## 🧪 Tests

Run declarative tests:
```bash
intent test
```

File: `tests/auth.flow.test.itml`  
Validates registration, verification and login flow.

---

## 📦 Publishing to Registry

```bash
intent package
intent publish
```

The Registry will validate:
- Lint + tests + policies
- Compile optimized versions for browsers
- Generate endpoints and persistent artifacts in CDN

---

## 🧠 Key Concepts

- **Intents** → Declarative purpose blocks  
- **Schemas** → Data contracts  
- **Policies** → Security, network, privacy  
- **Layouts** → Common context (navbar, theme, i18n)  
- **Workflows** → Action flows  
- **Render** → Pre-generated HTML/CSS/JS without frameworks

---

## 🧩 License

MIT — You can use and modify this example freely.
