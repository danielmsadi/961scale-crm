# 961scale CRM

Leads, clients, payments and invoices for 961scale. One static web app, hosted on GitHub Pages, with your data stored in a separate **private** GitHub repo.

## How it's built

| Part | Where it lives |
| --- | --- |
| The app (this folder) | Public repo, served by GitHub Pages |
| Your data (`data.json`) | Private repo, read and written through the GitHub API |
| Your token | Only on each device you connect (browser storage) |

Every change is saved as a commit in the private repo, so you get full history and can restore anything from GitHub.

## Setup (about 10 minutes, once)

### 1. Repo for the app (public)
1. GitHub → **New repository** → name it `961scale-crm` → Public → Create.
2. Upload every file in this folder (`index.html`, `sw.js`, `manifest.webmanifest`, the 4 PNG icons, this README).
3. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / root → Save.
4. After a minute your app is live at `https://<your-username>.github.io/961scale-crm/`.

### 2. Repo for the data (private)
1. GitHub → **New repository** → name it `961scale-data` → **Private** → tick **Add a README** → Create.
2. Leave it empty. The app creates `data.json` on the first save.

### 3. Token
1. GitHub → your avatar → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name: `961scale-crm`. Expiration: 1 year (set a reminder to renew).
3. Repository access: **Only select repositories** → `961scale-data`.
4. Permissions → Repository permissions → **Contents: Read and write**. Nothing else.
5. Generate, copy the token (`github_pat_…`).

### 4. Connect
Open the app link, fill in your username, `961scale-data`, and paste the token → **Connect GitHub**.

## Install

**iPhone / iPad:** open the link in Safari → Share → **Add to Home Screen**. Open the app from the home screen icon and connect there (home-screen apps keep their own storage, so connect inside the icon, not only in Safari).

**PC / Mac:** open the link in Chrome or Edge → click the **Install** icon at the right of the address bar (or menu → *Install 961scale CRM*). It opens in its own window, like a desktop app.

Connect each device once with the same token. They all read and write the same `data.json`.

## Good to know
- **Offline:** changes are kept on the device and sync when you're back online (the badge at the top shows *Offline · n*).
- **Two devices at once:** saves use GitHub's file version (sha). If the file changed on another device, the app reloads it and re-applies your changes, so nothing is overwritten.
- **Duplicates:** business names are compared ignoring capitals, spaces, punctuation and accents ("Café Beirut" = "cafe  beirut").
- **Invoices:** the PDF is created on the device (html2canvas + jsPDF from cdnjs), so creating one needs internet.
- **Lost phone:** revoke the token in GitHub → Settings → Developer settings. Your data stays safe in the repo.
- **Backup:** Settings → Export backup downloads a JSON copy any time.
