# xhisper-git (AUR)

AUR packaging repo for [xhisper](https://github.com/imaginalnika/xhisper) — dictate anywhere in Linux via Groq Whisper.

Tracks the upstream `main` branch. A daily GitHub Actions workflow detects new commits and pushes updated packages to AUR automatically.

## Maintainer next steps

### 1. Push this repo to GitHub

```bash
gh repo create ElijahLynn/xhisper-aur --public --source=. --push
```

### 2. Register on AUR

Go to [aur.archlinux.org](https://aur.archlinux.org), create an account, and add your SSH public key under **My Account → SSH Public Key**.

### 3. Submit the package to AUR

```bash
git clone ssh://aur@aur.archlinux.org/xhisper-git.git /tmp/xhisper-aur-submit
cp PKGBUILD /tmp/xhisper-aur-submit/
cd /tmp/xhisper-aur-submit
makepkg --printsrcinfo > .SRCINFO
git add PKGBUILD .SRCINFO
git commit -m "Initial submission"
git push
```

### 4. Add GitHub Actions secrets

In the `xhisper-aur` GitHub repo go to **Settings → Secrets and variables → Actions** and add:

- `AUR_SSH_PRIVATE_KEY` — SSH private key registered with your AUR account
- `AUR_USERNAME` — your AUR username
- `AUR_EMAIL` — your AUR email

After this the workflow runs daily, detects upstream commits, and pushes updates to AUR automatically. You can also trigger it manually via **Actions → Update AUR → Run workflow**.
