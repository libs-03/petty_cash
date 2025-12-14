# Project File Structure & Purposes

Complete guide to all files in your Petty Cash System for deployment reference.

## 📁 Root Level Files

### Entry Points
| File | Purpose | Status |
|------|---------|--------|
| `index.php` | Main entry point, routes to dashboards | ✅ Updated |
| `setup.php` | Database initialization (run once, then delete) | ⚠️ Delete after setup |
| `composer.json` | Project dependencies manifest | Upload as-is |

### Documentation Files (Created for Deployment)
| File | Purpose | Read |
|------|---------|------|
| `READY_FOR_DEPLOYMENT.md` | **START HERE** - Quick overview | First |
| `DEPLOYMENT_GUIDE.md` | Complete step-by-step guide | Before uploading |
| `PRE_DEPLOYMENT_CHECKLIST.md` | Verification checklist | Before each step |
| `CONFIGURATION_TEMPLATES.md` | Config file templates | When updating config |
| `QUICK_START_GUIDE.md` | After-deployment guide | After setup.php |
| `DEPLOYMENT_SUMMARY.md` | Summary of all changes | For reference |
| `PROJECT_FILES_GUIDE.md` | This file | For reference |

### Database Files
| File | Purpose | Action |
|------|---------|--------|
| `petty_cash_db.sql` | Database schema backup | Keep for reference |
| `patch.sql` | Any patches/updates | Keep for reference |
| `patch.diff` | Patch differences | Keep for reference |

### Legacy/Temp Files
| File | Purpose | Action |
|------|---------|--------|
| `composer-setup.php` | Composer installer | Upload if needed |
| `temp_login_styles.css` | Temporary styles | Upload if using |
| `printable_reports.php` | Report printing | Upload |
| `printable_liquidation.php` | Liquidation printing | Upload |
| `printable_request.php` | Request printing | Upload |
| `TODO.md` | Development notes | Optional to upload |
| `TODO_notifications.md` | Notification tasks | Optional to upload |

---

## 📁 /auth - Authentication Module

| File | Purpose |
|------|---------|
| `login.php` | Login & registration page |
| `email_verification.php` | Email verification handler |

**Security:** `.htaccess` controls access

---

## 📁 /admin - Admin Dashboard Module

| File | Purpose |
|------|---------|
| `dashboard.php` | Admin main dashboard |
| `get_pending_count.php` | Pending requests count API |

**Access:** Admin role only

---

## 📁 /employee - Employee Dashboard Module

| File | Purpose |
|------|---------|
| `dashboard.php` | Employee main dashboard |
| `add_request.php` | Submit new request |
| `edit_request.php` | Edit draft request |
| `delete_request.php` | Delete request |
| `liquidate.php` | Liquidate approved request |

**Access:** Employee role only

---

## 📁 /classes - Core Application Classes

| File | Purpose |
|------|---------|
| `database.php` | Database connection & PDO wrapper |
| `EmailSender.php` | PHPMailer wrapper for emails |

**Security:** Protected by `.htaccess` - no direct access

---

## 📁 /config - Configuration Files

| File | Purpose | Before Upload |
|------|---------|----------------|
| `email.php` | SMTP & email settings | ✅ Update with your email |

**Security:** Protected by `.htaccess` - no direct access

---

## 📁 /css - Stylesheet Files

| File | Purpose |
|------|---------|
| `style.css` | Main application styles |
| `employee_styles.css` | Employee dashboard styles |

---

## 📁 /uploads - File Upload Directory

| Subdirectory | Purpose | Uploads |
|--------------|---------|---------|
| `receipts/` | Receipt image storage | JPG, PNG, PDF |

**Security:** PHP execution prevented by `.htaccess`

---

## 📁 /vendor - Composer Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `phpmailer/phpmailer` | Latest | Email sending library |

**Upload:** All files required

---

## 🔒 Security Files (Created)

| File | Location | Purpose |
|------|----------|---------|
| `.htaccess` | Root | HTTPS redirect, security headers |
| `.htaccess` | `/classes/` | Prevent direct access |
| `.htaccess` | `/config/` | Prevent direct access |
| `.htaccess` | `/uploads/` | Prevent PHP execution |

---

## 📊 Upload Checklist by Category

### ✅ MUST UPLOAD

```
Index Level:
  ✓ index.php
  ✓ setup.php (run once, then delete)
  ✓ composer.json
  ✓ .htaccess (root)

Directories:
  ✓ /auth/
  ✓ /admin/
  ✓ /employee/
  ✓ /classes/
  ✓ /config/ (UPDATE FIRST)
  ✓ /css/
  ✓ /vendor/ (all composer files)
  ✓ /uploads/ (create if missing)
  ✓ .htaccess files in security folders
```

### ⚠️ CONDITIONAL UPLOAD

```
  ? /printable_*.php (if using print feature)
  ? temp_login_styles.css (if using)
  ? composer-setup.php (if needed)
  ? Documentation files (keep locally, optional on server)
```

### ❌ DO NOT UPLOAD

```
  ✗ .git/ directory
  ✗ .gitignore
  ✗ node_modules/
  ✗ .env files
  ✗ Local configuration backups
  ✗ This guide (save locally)
```

### 🗑️ DELETE AFTER UPLOAD

```
  ✗ setup.php (SECURITY CRITICAL)
```

---

## 🔧 Configuration Before Upload

### Update These Files:

#### 1. `config/email.php`
```php
define('SMTP_USERNAME', 'your-email@gmail.com');
define('SMTP_PASSWORD', 'xxxx xxxx xxxx xxxx'); // 16-char app password
define('FROM_EMAIL', 'your-email@gmail.com');
define('BASE_URL', 'https://yourdomain.infinityfree.com');
```

#### 2. `classes/database.php`
```php
private $host = 'sql12345.infinityfree.com';
private $db_name = 'if0_xxxxx_yourdbname';
private $username = 'if0_xxxxx_yourdbuser';
private $password = 'YourDatabasePassword';
```

---

## 📈 Directory Tree Overview

```
petty_cash_system/
├── index.php (UPDATED - entry point)
├── setup.php (run once, delete after)
├── composer.json
├── .htaccess (CREATED - security)
│
├── /auth
│   ├── login.php
│   └── email_verification.php
│
├── /admin
│   ├── dashboard.php
│   └── get_pending_count.php
│
├── /employee
│   ├── dashboard.php
│   ├── add_request.php
│   ├── edit_request.php
│   ├── delete_request.php
│   └── liquidate.php
│
├── /classes (PROTECTED)
│   ├── database.php
│   ├── EmailSender.php
│   └── .htaccess (CREATED)
│
├── /config (PROTECTED)
│   ├── email.php (UPDATE BEFORE UPLOAD)
│   └── .htaccess (CREATED)
│
├── /css
│   ├── style.css
│   └── employee_styles.css
│
├── /uploads (SECURE)
│   ├── receipts/
│   └── .htaccess (CREATED)
│
└── /vendor
    ├── autoload.php
    └── phpmailer/ (all files)
```

---

## 📝 File Size Reference

| Component | Approx Size | Upload Time |
|-----------|------------|-------------|
| PHP files | ~200 KB | <1 min |
| CSS files | ~50 KB | <1 min |
| Vendor (phpmailer) | ~3 MB | 2-5 min |
| Documentation | ~200 KB | <1 min |
| **TOTAL** | **~3.5 MB** | **5-10 min** |

*Times vary based on FTP connection speed*

---

## 🔐 Security Summary

### Protected Directories
- `/classes/` → PHP execution blocked
- `/config/` → Direct access blocked
- `/uploads/` → PHP execution blocked

### .htaccess Protections
- HTTPS redirect enabled
- Directory listing disabled
- Sensitive file access blocked
- Security headers added

### Best Practices Implemented
- Password hashing (bcrypt)
- Session-based authentication
- Email verification required
- CSRF tokens (if implemented)
- File upload restrictions

---

## 🚀 Deployment Order

1. **Prepare** → Update config files locally
2. **Test** → Test locally (optional but recommended)
3. **Connect** → FTP to InfinityFree
4. **Upload** → Upload all files to public_html/
5. **Initialize** → Run setup.php
6. **Delete** → Remove setup.php (security critical)
7. **Configure** → Create admin account
8. **Verify** → Test all features
9. **Monitor** → Check error logs

---

## 📞 Quick Reference

### Important Files to Update Before Upload:
1. `config/email.php` → Your email & app password
2. `classes/database.php` → InfinityFree database credentials

### Important Files to Delete After Upload:
1. `setup.php` → Delete immediately after running

### Important Files Already Created:
1. `.htaccess` files (4 total) → Security configuration
2. Documentation files (6 total) → Deployment guides

---

## ✨ Final Verification

Before uploading, ensure:

- [ ] All files are in correct directories
- [ ] `config/email.php` is updated with your credentials
- [ ] `classes/database.php` is updated with database credentials
- [ ] `.htaccess` files are present in all 4 locations
- [ ] `/uploads/receipts/` directory exists
- [ ] All necessary files will be uploaded
- [ ] Documentation files are saved locally for reference
- [ ] `setup.php` deletion is planned for after setup

---

**This guide helps you understand every file in your Petty Cash System and ensures smooth deployment.**

For step-by-step deployment instructions, see `DEPLOYMENT_GUIDE.md`

**Created:** December 14, 2025  
**System Version:** 1.0
