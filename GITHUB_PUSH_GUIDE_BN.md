# GitHub-এ প্রজেক্ট পুশ করার নির্দেশনা

এই প্রজেক্টের folder এখনো Git repository নয়। নিচের ধাপগুলো Windows PowerShell-এ অনুসরণ করুন। এই workspace-এর `.gitignore`-এ `.env`, `.venv`, `db.sqlite3`, `media` এবং `staticfiles` বাদ দেওয়া আছে—এগুলো GitHub-এ আপলোড করবেন না।

## ১. GitHub-এ খালি repository তৈরি করুন

GitHub-এ **New repository** নির্বাচন করে repository-টি **Private** রাখুন। README, `.gitignore` বা license GitHub থেকে তৈরি করবেন না; local project-এ এগুলো আগে থেকেই আছে।

## ২. Local project যাচাই করুন

```powershell
Set-Location 'D:\MY_WEB_SERVUCE_PYTHON'
git --version
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py test
```

`.env` বা database যেন staged না হয় তা নিশ্চিত করুন:

```powershell
git init
git branch -M main
git check-ignore -v .env .venv db.sqlite3 media staticfiles
git status --short --ignored
```

এখানে `.env`, `.venv`, `db.sqlite3`, `media` ও `staticfiles` ignored হিসেবে দেখানো উচিত।

## ৩. Commit ও remote যোগ করুন

```powershell
git add .
git status --short
git diff --cached --name-only
```

তালিকায় `.env`, `db.sqlite3`, ব্যক্তিগত credential বা local media থাকলে commit করবেন না। এরপর:

```powershell
git commit -m "Set ABS Cyber Defense branding"
git remote add origin "https://github.com/USERNAME/REPOSITORY.git"
git push -u origin main
```

`USERNAME` ও `REPOSITORY` আপনার GitHub তথ্য দিয়ে বদলাবেন। GitHub authentication চাইলে browser sign-in বা Git Credential Manager ব্যবহার করুন; token/secret-কে source code, `.env.example`, commit message বা chat-এ লিখবেন না।

## ৪. Push যাচাই করুন

```powershell
git status
git remote -v
```

GitHub repository-তে source files দেখা গেলে push সফল। GitHub-এ আগে থেকে README বা অন্য commit তৈরি করে থাকলে `--force` ব্যবহার করবেন না; আগে remote history যাচাই করে merge/pull করুন।

## মনে রাখবেন

GitHub-এ source push করলেই website public hosting-এ চালু হয় না। Hosting server-এ environment variables নিরাপদে configure করে, code deploy করে এবং `python manage.py migrate` চালিয়ে আলাদাভাবে deploy করতে হবে। Production secret কখনো GitHub-এ push করবেন না।
