# Publish this folder as GitHub repo then Packagist

This directory is a **standalone copy** of the Trimis PHP SDK with `composer.json`, `src/`, and `README.md` at the root — ready to be its own Git repo.

## Step 1: Create the GitHub repo

1. Go to https://github.com/new
2. Repository name: **trimis-php**
3. Owner: **trimis-ro** (or your org)
4. Public, no README (this folder already has one)
5. Create repository

## Step 2: Push this folder to GitHub

From your **server or machine** where this folder lives (e.g. `trimis.ro/trimis-php`):

```bash
cd /var/www/trimis.ro/trimis-php

git init
git add .
git commit -m "Initial commit - Trimis PHP SDK v1.0.0"
git branch -M main
git remote add origin https://github.com/trimis-ro/trimis-php.git
git push -u origin main
```

(Replace `trimis-ro` with your GitHub org/username if different.)

## Step 3: Tag a version (for Packagist)

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Step 4: Submit on Packagist

1. Go to https://packagist.org/ and log in (e.g. with GitHub).
2. Click **Submit**.
3. Repository URL: `https://github.com/trimis-ro/trimis-php`
4. Click **Check** then **Submit**.

After that, anyone can run:

```bash
composer require trimis/trimis-php
```

## Keeping in sync with `sdk/php/`

When you change the main app’s `sdk/php/` (e.g. under `var/www/trimis.ro/sdk/php/`), copy the updated files into this folder and commit/push:

- `composer.json`
- `README.md`
- `src/TrimisClient.php`

Then bump the version tag if needed and use **Update** on Packagist or rely on the GitHub webhook.
