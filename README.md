# Hi, I'm Nikiforos 👋🏻

Junior Python backend developer from Greece. I build and run **[nikiforos.vip](https://nikiforos.vip)**, a self-hosted platform of Flask apps that share one login, from the code down to the server it runs on.

Before tech I served 6 years in the Hellenic Army as a Staff Sergeant. I started programming in March 2026.

---

## The platform

```mermaid
flowchart TB
    U([User]) --> CF[Cloudflare<br/>DNS · Tunnel · Turnstile]
    CF --> NG[nginx]

    subgraph Server["Ubuntu VM · gunicorn · systemd"]
        NG --> AUTH[Auth<br/>login · sessions · roles]
        NG --> AI[PersonalAI<br/>chatbot]
        NG --> URL[URL Shortener]
        NG --> DET[TheDetective<br/>security scan]
        NG --> DL[DownloadMyApps]
        NG --> ADM[AdminSuperpowers]

        AI & DET & DL & ADM -. "role / user checks" .-> AUTH
        AUTH --> DB[(MariaDB)]
        URL --> DB
        ADM --> DB
        DL --> DB
        AI --> OL[Ollama<br/>local LLM]
    end

    MON[ServerUptimeMonitor<br/>Google Cloud] -. health checks .-> CF
    MON -. alerts .-> PH([iMessage])
```

One signed session cookie is shared across all subdomains. Every app checks the session on each request, and apps that need more (admin rights, user role, email) ask the Auth service server-to-server.

## Projects

| Repo | What it does | Highlights |
|---|---|---|
| [**Auth**](https://github.com/RodPy6/Auth) | Central sign-up, login and account management for every app | bcrypt passwords, Fernet-encrypted emails with HMAC lookups, rate limiting, email verification, Cloudflare Turnstile, account deletion across services with resume-on-failure |
| [**PersonalAI**](https://github.com/RodPy6/PersonalAI) | Chatbot with a custom persona and per-session memory | Runs on a local model through Ollama (moved off a cloud API), session summaries as long-term memory |
| [**url_shortener**](https://github.com/RodPy6/url_shortener) | Short links, optionally password-protected | Random tokens via `secrets`, bcrypt-hashed link passwords, limited access attempts |
| [**TheDetective**](https://github.com/RodPy6/TheDetective) | Checks the user's IP and email for exposure | Shodan InternetDB, proxycheck.io (VPN detection), XposedOrNot (breaches) |
| [**DownloadMyApps**](https://github.com/RodPy6/DownloadMyApps) | Download page for apps I've built | Role-based access enforced server-side on every download, files stored by id (no user-supplied paths) |
| [**AdminSuperpowers**](https://github.com/RodPy6/AdminSuperpowers) | Admin dashboard for the whole platform | Themes, landing page, uptime monitor control, app uploads with OS detection from the zip's contents |
| [**ServerUptimeMonitor**](https://github.com/RodPy6/ServerUptimeMonitor) | Watches every service from outside the server | Runs on Google Cloud, sends an iMessage when a service goes down and when it recovers |

## Stack

**Backend:** Python · Flask · REST APIs · requests
**Data:** MariaDB / MySQL · SQLite
**Security:** bcrypt · Fernet · HMAC · Cloudflare Turnstile · gitleaks
**Infrastructure:** Ubuntu · nginx · gunicorn · systemd · Cloudflare Tunnel · Google Cloud
**AI:** Ollama (Dolphin-Mistral)

## What's next

- Tests and CI for Auth
- Whisper: an end-to-end encrypted chat (libsodium) where the server only stores what it can't read

---

I use AI tools for the frontends, the documentation, code reviews and keeping track of my progress. The backend code, the infrastructure and the design decisions are my own.

📫 [LinkedIn](https://www.linkedin.com/in/nikiforos-rodopoulos-471151219/) · [nikiforos.vip](https://nikiforos.vip)
