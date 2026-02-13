# 📚 Panduan Lengkap Git & GitHub

Repositori ini berisi panduan dasar penggunaan Git dan GitHub untuk pemula hingga menengah.

## 📖 Daftar Isi

1. [Apa itu Git?](#apa-itu-git)
2. [Instalasi Git](#instalasi-git)
3. [Konfigurasi Awal](#konfigurasi-awal)
4. [Perintah Dasar Git](#perintah-dasar-git)
5. [Bekerja dengan GitHub](#bekerja-dengan-github)
6. [Workflow Git](#workflow-git)
7. [Branching & Merging](#branching--merging)
8. [Do's and Don'ts](#dos-and-donts)
9. [Tips & Tricks](#tips--tricks)
10. [Troubleshooting](#troubleshooting)

---

## Apa itu Git?

**Git** adalah sistem kontrol versi terdistribusi (distributed version control system) yang digunakan untuk melacak perubahan dalam kode sumber selama pengembangan perangkat lunak.

**GitHub** adalah platform hosting berbasis web untuk repositori Git yang menyediakan fitur kolaborasi, issue tracking, dan banyak lagi.

---

## Instalasi Git

### Windows
```bash
# Download dari https://git-scm.com/download/win
# Atau gunakan winget
winget install Git.Git
```

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install git
```

### macOS
```bash
brew install git
```

Verifikasi instalasi:
```bash
git --version
```

---

## Konfigurasi Awal

Setelah instalasi, konfigurasikan identitas Anda:

```bash
# Set nama dan email (wajib)
git config --global user.name "Nama Anda"
git config --global user.email "email@example.com"

# Set editor default (opsional)
git config --global core.editor "code --wait"  # untuk VS Code
git config --global core.editor "vim"          # untuk Vim

# Lihat semua konfigurasi
git config --list

# Lihat konfigurasi spesifik
git config user.name
```

---

## Perintah Dasar Git

### 🆕 Membuat Repositori Baru

```bash
# Inisialisasi repositori baru di folder saat ini
git init

# Clone repositori yang sudah ada
git clone <url-repository>

# Clone ke folder dengan nama spesifik
git clone <url-repository> <nama-folder>
```

### 📊 Status & Informasi

```bash
# Cek status file (modified, staged, untracked)
git status

# Cek status singkat
git status -s

# Lihat riwayat commit
git log

# Lihat log singkat (satu baris per commit)
git log --oneline

# Lihat log dengan grafik branch
git log --oneline --graph --all

# Lihat perbedaan yang belum di-stage
git diff

# Lihat perbedaan yang sudah di-stage
git diff --staged
```

### ➕ Menambahkan & Menyimpan Perubahan

```bash
# Tambahkan file tertentu ke staging area
git add <nama-file>

# Tambahkan semua file yang berubah
git add .

# Tambahkan semua file dengan ekstensi tertentu
git add *.js

# Commit perubahan dengan pesan
git commit -m "Pesan commit yang deskriptif"

# Add dan commit sekaligus (hanya untuk file yang sudah tracked)
git commit -am "Pesan commit"

# Ubah pesan commit terakhir (belum di-push)
git commit --amend -m "Pesan baru"
```

### 🔄 Sinkronisasi dengan Remote

```bash
# Tambahkan remote repository
git remote add origin <url-repository>

# Lihat daftar remote
git remote -v

# Push ke branch tertentu
git push origin <nama-branch>

# Push pertama kali (set upstream)
git push -u origin main

# Pull perubahan dari remote
git pull origin <nama-branch>

# Fetch perubahan tanpa merge
git fetch origin
```

### 🌿 Branching & Merging

```bash
# Lihat semua branch
git branch

# Lihat semua branch termasuk remote
git branch -a

# Buat branch baru
git branch <nama-branch>

# Pindah ke branch lain
git checkout <nama-branch>

# Buat dan langsung pindah ke branch baru
git checkout -b <nama-branch>

# Cara baru (Git 2.23+)
git switch <nama-branch>
git switch -c <nama-branch>

# Merge branch ke branch saat ini
git merge <nama-branch>

# Hapus branch
git branch -d <nama-branch>

# Force delete branch (hati-hati!)
git branch -D <nama-branch>

# Hapus remote branch
git push origin --delete <nama-branch>
```

### ↩️ Membatalkan Perubahan

```bash
# Buang perubahan di working directory (belum di-add)
git checkout -- <nama-file>
# Atau (Git 2.23+)
git restore <nama-file>

# Unstage file (batalkan git add)
git reset HEAD <nama-file>
# Atau (Git 2.23+)
git restore --staged <nama-file>

# Reset ke commit tertentu (keep changes)
git reset --soft <commit-hash>

# Reset ke commit tertentu (discard changes) - HATI-HATI!
git reset --hard <commit-hash>

# Revert commit (buat commit baru yang membatalkan)
git revert <commit-hash>
```

### 🗃️ Stashing (Simpan Sementara)

```bash
# Simpan perubahan sementara
git stash

# Simpan dengan pesan
git stash save "Pesan stash"

# Lihat daftar stash
git stash list

# Terapkan stash terakhir
git stash apply

# Terapkan dan hapus stash terakhir
git stash pop

# Hapus stash tertentu
git stash drop stash@{0}

# Hapus semua stash
git stash clear
```

---

## Bekerja dengan GitHub

### 🔑 SSH Setup (Recommended)

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "email@example.com"

# Start SSH agent
eval "$(ssh-agent -s)"

# Add SSH key
ssh-add ~/.ssh/id_ed25519

# Copy public key (Linux/macOS)
cat ~/.ssh/id_ed25519.pub

# Copy public key (Windows)
type %userprofile%\.ssh\id_ed25519.pub
```

Kemudian tambahkan public key ke GitHub:
1. GitHub → Settings → SSH and GPG keys → New SSH key
2. Paste public key dan save

### 📦 Membuat Repository di GitHub

**Via Website:**
1. Klik tombol "+" → New repository
2. Isi nama dan deskripsi
3. Pilih public/private
4. Opsional: Add README, .gitignore, license
5. Klik "Create repository"

**Hubungkan dengan local repository:**
```bash
# Jika repository sudah ada di local
git remote add origin git@github.com:username/repo-name.git
git branch -M main
git push -u origin main

# Jika mulai dari awal
git init
git add .
git commit -m "Initial commit"
git remote add origin git@github.com:username/repo-name.git
git branch -M main
git push -u origin main
```

### 🔀 Pull Request Workflow

```bash
# 1. Fork repository (via GitHub website)

# 2. Clone fork Anda
git clone git@github.com:your-username/repo-name.git

# 3. Tambahkan upstream (repository asli)
git remote add upstream git@github.com:original-owner/repo-name.git

# 4. Buat branch untuk fitur baru
git checkout -b feature/nama-fitur

# 5. Buat perubahan dan commit
git add .
git commit -m "Add: fitur baru"

# 6. Push ke fork Anda
git push origin feature/nama-fitur

# 7. Buat Pull Request via GitHub website

# 8. Sinkronisasi dengan upstream
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

### 📌 GitHub Issues & Projects

- **Issues**: Untuk melacak bug, fitur, atau tugas
- **Labels**: Kategorisasi issues (bug, enhancement, documentation, dll)
- **Milestones**: Grup issues untuk rilis tertentu
- **Projects**: Kanban board untuk manajemen proyek

---

## Workflow Git

### 🔄 Workflow Standar (Feature Branch)

```
main (production)
  ↓
develop (development)
  ↓
feature/new-feature (fitur baru)
```

**Langkah-langkah:**
```bash
# 1. Update develop branch
git checkout develop
git pull origin develop

# 2. Buat feature branch
git checkout -b feature/user-authentication

# 3. Kerjakan fitur, commit secara berkala
git add .
git commit -m "Add: login form"

# 4. Push feature branch
git push origin feature/user-authentication

# 5. Buat Pull Request ke develop

# 6. Setelah di-review dan di-merge, hapus branch
git checkout develop
git pull origin develop
git branch -d feature/user-authentication
```

### 🚀 Gitflow Workflow

```
main          - Production-ready code
  ↓
develop       - Integration branch
  ↓
feature/*     - Feature development
hotfix/*      - Emergency fixes
release/*     - Release preparation
```

---

## Branching & Merging

### 📋 Naming Convention

```bash
# Feature branches
feature/user-login
feature/payment-integration

# Bug fixes
fix/login-error
fix/null-pointer-exception

# Hotfix (urgent production fixes)
hotfix/security-patch

# Release
release/v1.2.0

# Experimental
experiment/new-algorithm
```

### 🔀 Merge vs Rebase

**Merge** (menyimpan history)
```bash
git checkout main
git merge feature/new-feature
```

**Rebase** (linear history)
```bash
git checkout feature/new-feature
git rebase main
```

**Interactive Rebase** (membersihkan commit history)
```bash
git rebase -i HEAD~3  # Interactive rebase 3 commit terakhir
```

---

## Do's and Don'ts

### ✅ DO's (Yang Harus Dilakukan)

1. **✅ Commit sering dengan pesan yang jelas**
   ```bash
   # Good
   git commit -m "Add: user authentication feature"
   git commit -m "Fix: null pointer in login controller"
   git commit -m "Update: user model validation"
   
   # Bad
   git commit -m "fix"
   git commit -m "update"
   git commit -m "asdfasdf"
   ```

2. **✅ Pull sebelum push**
   ```bash
   git pull origin main
   git push origin main
   ```

3. **✅ Gunakan .gitignore**
   ```bash
   # Contoh .gitignore
   node_modules/
   .env
   .DS_Store
   *.log
   dist/
   build/
   ```

4. **✅ Review perubahan sebelum commit**
   ```bash
   git diff
   git status
   ```

5. **✅ Gunakan branch untuk fitur baru**
   ```bash
   git checkout -b feature/new-feature
   ```

6. **✅ Tulis commit message yang deskriptif**
   - Gunakan format: `Type: Brief description`
   - Type: Add, Fix, Update, Remove, Refactor, etc.
   - Contoh: `Add: user registration endpoint`

7. **✅ Backup branch penting**
   ```bash
   git branch backup-main main
   ```

8. **✅ Gunakan SSH untuk GitHub**
   - Lebih aman dan tidak perlu password berulang kali

### ❌ DON'Ts (Yang Harus Dihindari)

1. **❌ Jangan commit file sensitif**
   - API keys, passwords, tokens
   - Gunakan `.env` dan tambahkan ke `.gitignore`

2. **❌ Jangan commit ke main/master langsung**
   - Selalu gunakan branch untuk development
   - Merge via Pull Request

3. **❌ Jangan force push ke branch publik**
   ```bash
   # DANGER! Jangan lakukan ini di branch yang digunakan orang lain
   git push -f origin main
   ```

4. **❌ Jangan commit file generated/compiled**
   - `node_modules/`, `dist/`, `build/`, `.class`, `.o`
   - Tambahkan ke `.gitignore`

5. **❌ Jangan commit perubahan yang tidak terkait dalam satu commit**
   ```bash
   # Bad: Fix login + Add payment dalam satu commit
   # Good: Pisahkan menjadi 2 commit terpisah
   ```

6. **❌ Jangan gunakan `git add .` tanpa cek**
   - Cek dulu dengan `git status`
   - Gunakan `git add -p` untuk review interaktif

7. **❌ Jangan hapus history yang sudah di-push**
   - Gunakan `git revert` bukan `git reset --hard`

8. **❌ Jangan commit credential atau sensitive data**
   - Jika sudah terlanjur: gunakan tools seperti `git-filter-repo` atau `BFG Repo-Cleaner`

---

## Tips & Tricks

### 🎯 Commit Message Convention

Format yang recommended:
```
Type: Brief description

Optional body explaining what and why
Optional footer (issue references, breaking changes)
```

**Types:**
- `Add:` Menambahkan fitur baru
- `Fix:` Memperbaiki bug
- `Update:` Mengupdate fitur yang ada
- `Remove:` Menghapus fitur
- `Refactor:` Refactoring code
- `Docs:` Perubahan dokumentasi
- `Style:` Format, missing semicolons, dll
- `Test:` Menambahkan atau memperbaiki test
- `Chore:` Maintenance tasks

**Contoh:**
```bash
git commit -m "Add: user authentication with JWT

Implemented login and register endpoints with JSON Web Token
for secure authentication. Includes password hashing with bcrypt.

Closes #123"
```

### 🔍 Searching & Finding

```bash
# Cari commit yang mengandung string tertentu
git log -S "function_name"

# Cari dalam commit message
git log --grep="fix bug"

# Cari siapa yang terakhir mengubah baris tertentu
git blame <file>

# Lihat perubahan dalam commit tertentu
git show <commit-hash>
```

### 🎨 Git Aliases

Tambahkan ke `~/.gitconfig`:
```bash
[alias]
    st = status
    co = checkout
    br = branch
    ci = commit
    unstage = reset HEAD --
    last = log -1 HEAD
    visual = log --oneline --graph --all
    amend = commit --amend --no-edit
```

Atau via command:
```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.visual "log --oneline --graph --all"
```

### 📝 Template .gitignore

Untuk berbagai bahasa/framework, gunakan: https://gitignore.io

Contoh untuk Node.js:
```
# Dependencies
node_modules/
package-lock.json
yarn.lock

# Environment
.env
.env.local
.env.*.local

# Logs
logs
*.log
npm-debug.log*

# Editor
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Build
dist/
build/
.next/
out/
```

### 🌐 Mempercantik Log

```bash
# Log dengan format custom
git log --pretty=format:"%h - %an, %ar : %s"

# Log dengan graph dan warna
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit

# Simpan sebagai alias
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

---

## Troubleshooting

### ⚠️ Masalah Umum & Solusi

#### 1. **Lupa pull sebelum push (conflict)**
```bash
# Jika muncul error saat push
git pull origin main
# Resolve conflicts jika ada
git add .
git commit -m "Merge: resolve conflicts"
git push origin main
```

#### 2. **Commit ke branch yang salah**
```bash
# Pindahkan commit terakhir ke branch lain
git log --oneline  # Catat hash commit
git checkout target-branch
git cherry-pick <commit-hash>
git checkout wrong-branch
git reset --hard HEAD~1  # Hapus commit dari branch salah
```

#### 3. **Ingin membatalkan commit terakhir**
```bash
# Keep changes (soft reset)
git reset --soft HEAD~1

# Discard changes (hard reset) - HATI-HATI!
git reset --hard HEAD~1
```

#### 4. **File sudah terlanjur di-track padahal ada di .gitignore**
```bash
# Remove from git but keep in filesystem
git rm --cached <file>
git rm --cached -r <folder>

git commit -m "Remove: tracked files from gitignore"
git push
```

#### 5. **Credential/password tersimpan yang salah**
```bash
# Windows
git config --global --unset credential.helper
cmdkey /delete:target=git:https://github.com

# Linux/macOS
git config --global --unset credential.helper
```

#### 6. **Merge conflict**
```bash
# Lihat file yang conflict
git status

# Edit file, hapus conflict markers:
# <<<<<<< HEAD
# =======
# >>>>>>> branch-name

# Setelah resolve
git add <resolved-files>
git commit -m "Merge: resolve conflicts"

# Atau abort merge
git merge --abort
```

#### 7. **Accidentally committed to main instead of branch**
```bash
# Create branch from current state
git branch feature-branch

# Reset main to remote state
git reset --hard origin/main

# Switch to feature branch
git checkout feature-branch
```

#### 8. **Need to undo a public commit**
```bash
# Don't use reset if already pushed!
# Use revert instead
git revert <commit-hash>
git push origin main
```

---

## 📚 Referensi & Resources

### Official Documentation
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [GitHub Skills](https://skills.github.com/)

### Interactive Learning
- [Learn Git Branching](https://learngitbranching.js.org/)
- [Git Immersion](http://gitimmersion.com/)
- [Oh My Git!](https://ohmygit.org/) - Game untuk belajar Git

### Cheat Sheets
- [GitHub Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Atlassian Git Cheat Sheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

### Tools & Extensions
- [GitKraken](https://www.gitkraken.com/) - GUI for Git
- [Sourcetree](https://www.sourcetreeapp.com/) - Free Git GUI
- [GitHub Desktop](https://desktop.github.com/) - Official GitHub GUI
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - VS Code extension

---

## 🤝 Contributing

Jika ingin menambahkan tips atau memperbaiki panduan ini, silakan buat Pull Request!

---

## 📄 License

Panduan ini bersifat open source dan bebas digunakan untuk pembelajaran.

---

**Happy Coding! 🚀**

_Last updated: 2026-02-13_
