# 🚀 Setup, GitHub Push & Live Deploy — Step by Step

This guide takes you from the files on your computer to **(1)** a GitHub repo that looks like you built it and **(2)** a live public link you can put on your resume.

Total time: ~20–30 minutes. No coding required — just copy/paste.

---

## Part 0 — What you need

- A **GitHub** account → https://github.com/join
- A **Streamlit Community Cloud** account (free) → https://share.streamlit.io (sign in with GitHub)
- **Git** installed → https://git-scm.com/downloads
- Three **free** API keys (Part 1 below)

---

## Part 1 — Get the free API keys

The app needs three keys. All are free. Get them first so the live demo actually responds.

| Key | Where to get it | Powers |
|-----|-----------------|--------|
| **GOOGLE_API_KEY** | https://aistudio.google.com/apikey → "Create API key" | Embeddings / semantic search |
| **GROQ_API_KEY** | https://console.groq.com/keys → "Create API Key" | Query expansion (Llama 3.3) |
| **CEREBRAS_API_KEY** | https://cloud.cerebras.ai → sign up → API Keys → "Generate" | Answer generation (GPT-OSS-120B) |

Paste all three somewhere safe (Notepad). **Never** commit them to GitHub.

> Optional `COHERE_API_KEY` (https://dashboard.cohere.com/api-keys) enables extra reranking. The app runs fine without it.

---

## Part 2 — Personalise the project (2 minutes)

Replace two placeholders so the repo looks like yours. In **`README.md`** and **`LICENSE`**, find-and-replace:

- `YOUR_GITHUB_USERNAME` → your actual GitHub username
- `YOUR-APP-NAME` → the app URL you pick in Part 5 (e.g. `nyaybot-yourname`)

Any editor (VS Code, Notepad++) does project-wide find & replace.

---

## Part 3 — Test locally (optional but recommended)

```bash
# from inside the NyayBot folder
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # macOS/Linux

pip install -r requirements.txt

copy .env.example .env           # Windows   (cp on macOS/Linux)
# open .env and paste your three real keys

streamlit run app.py
```

Browser opens `http://localhost:8501`. Ask *"What happens if someone steals my phone?"* — you should get an answer with BNS + IPC sections. If so, you're ready to deploy.

---

## Part 4 — Push to GitHub (make it "yours")

### 4a. Create an empty repo
https://github.com/new →
- **Name:** `NyayBot`  ·  **Public**
- **Do NOT** add README/.gitignore/license (you already have them)
- **Create repository**

### 4b. Push from your computer
Terminal **inside the NyayBot folder** (replace `YOUR_GITHUB_USERNAME`):

```bash
git init
git add .
git commit -m "Initial commit: NyayBot — RAG legal assistant for Indian criminal law"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/NyayBot.git
git push -u origin main
```

> If Git asks for a password, use a **Personal Access Token**
> (GitHub → Settings → Developer settings → Personal access tokens → `repo` scope).

Refresh your repo page — all files, README, and banner appear. That's your **resume repo link.**

> ✅ You run `git init` and commit under your own name, so the history and contribution graph show **you** as author.

---

## Part 5 — Deploy the live link (Streamlit Cloud)

1. https://share.streamlit.io → **sign in with GitHub**.
2. **"Create app"** → **"Deploy a public app from GitHub"**.
3. Set:
   - **Repository:** `YOUR_GITHUB_USERNAME/NyayBot`
   - **Branch:** `main`
   - **Main file path:** `app.py`
   - **App URL:** e.g. `nyaybot-yourname` → becomes `https://nyaybot-yourname.streamlit.app`
4. **"Advanced settings" → "Secrets"**, paste (exact TOML format):

   ```toml
   GOOGLE_API_KEY = "your-google-gemini-api-key"
   GROQ_API_KEY = "your-groq-api-key"
   CEREBRAS_API_KEY = "your-cerebras-api-key"
   ```

5. **Deploy**. First build ~3–5 min.

You get a public URL like **`https://nyaybot-yourname.streamlit.app`** — your **live resume link.**

---

## Part 6 — On your resume

> **NyayBot — AI Legal Assistant for Indian Criminal Law**
> RAG chatbot over 893 BNS/IPC sections. Hybrid BM25 + FAISS retrieval, multi-query
> expansion, zero-hallucination prompting. Python · LangChain · Streamlit · FAISS.
> Live: nyaybot-yourname.streamlit.app · Code: github.com/YOUR_GITHUB_USERNAME/NyayBot

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Build fails on Streamlit Cloud | Check logs — usually a missing secret. Confirm all 3 keys in the Secrets box. |
| App loads but answers error | A key is wrong/expired. Re-check the three keys. |
| "This app has gone to sleep" | Free apps sleep after inactivity; the wake button restarts it in ~30s. |
| Push rejected / auth failed | Use a Personal Access Token, not your password. |
| Banner missing in README | Ensure `assets/` was committed (`git add assets` then push). |

---

*The repo is ready to go — you only add your own API keys and username.*
