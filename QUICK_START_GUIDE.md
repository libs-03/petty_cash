# Petty Cash System - Quick Start Guide

## Login and First Steps

After deploying to your infinityfree domain, follow these steps:

### Step 1: Initialize the System

1. Visit: `https://yourdomain.infinityfree.com/setup.php`
2. Wait for the message "Database setup complete."
3. **Important:** Delete the `setup.php` file immediately after this step

### Step 2: Create Your Admin Account

1. Go to: `https://yourdomain.infinityfree.com/auth/login.php`
2. Click "Don't have an account? Register here"
3. Fill in the registration form:
   - Username: [Choose a strong username]
   - Password: [Choose a strong password]
   - Name: [Your name]
   - Department: Administration (or your dept)
   - Email: [Your email - must be active]
   - Role: Admin
4. Click "Register"
5. You'll receive a verification email
6. Click the verification link in the email
7. Return to login and log in with your credentials

### Step 3: Access Admin Dashboard

1. After logging in as admin, you'll be redirected to `/admin/dashboard.php`
2. You can now:
   - View pending requests
   - Approve/reject employee requests
   - Generate reports
   - Manage the system

### Step 4: Create Employee Accounts

Employees can create their own accounts:

1. They visit: `https://yourdomain.infinityfree.com/auth/login.php`
2. Click "Don't have an account? Register here"
3. Fill in their information
4. Verify their email
5. Log in to access the employee dashboard

---

## User Roles and Permissions

### Admin Role

Can:
- View all pending requests
- Approve or reject requests
- View all generated reports
- View system dashboard with statistics
- Access pending count widget

### Employee Role

Can:
- Submit petty cash requests
- Upload receipt images
- View their own submitted requests
- Generate reports for their requests
- Liquidate approved requests

---

## Common Tasks

### For Admins

#### Viewing Pending Requests

1. Log in as Admin
2. Go to Admin Dashboard
3. See "Pending Requests" count
4. Click to view details
5. Approve or reject each request

#### Generating Reports

1. Go to Admin Dashboard
2. Click "Generate Report"
3. Select date range
4. View comprehensive report
5. Print or export if needed

### For Employees

#### Submitting a Request

1. Log in as Employee
2. Click "Add Request"
3. Fill in:
   - Request name
   - Amount
   - Description
   - Upload receipt image
4. Click "Submit"
5. Wait for admin approval

#### Liquidating Approved Request

1. Go to Employee Dashboard
2. Find approved request
3. Click "Liquidate"
4. Confirm liquidation
5. Request is now completed

---

## Email Setup Verification

### Test Email Sending

1. As Admin or Employee
2. Submit a request
3. Admin should receive notification email
4. Check your email for verification message

If emails are not arriving:
1. Check spam/junk folder
2. Verify email settings in `/config/email.php`
3. Check InfinityFree error logs
4. Verify Gmail app password is correct

---

## File Management

### Uploaded Receipts

Receipts are stored in: `/uploads/receipts/`

### System Files

Important directories:
- `/auth/` - Login and registration pages
- `/admin/` - Admin dashboard and functions
- `/employee/` - Employee dashboard and functions
- `/classes/` - Core application classes
- `/config/` - Configuration files
- `/css/` - Styling files

---

## Database Information

Your database contains these main tables:

- `users` - User accounts (admin and employee)
- `requests` - Petty cash requests
- `email_verification` - Email verification codes

---

## Troubleshooting Common Issues

### Can't Login

1. Verify username and password
2. Check if email is verified (check your email inbox)
3. Clear browser cookies
4. Try a different browser

### Not Receiving Emails

1. Check spam/junk folder
2. Verify email in `/config/email.php` is correct
3. Verify Gmail app password is correct
4. Check system error logs

### Can't Upload Receipts

1. Ensure `/uploads/receipts/` directory exists
2. Check directory permissions (755)
3. Verify file is in supported format (jpg, png, pdf, etc.)
4. Check file size is not too large

### Reports Not Generating

1. Ensure date range is valid
2. Check database connection
3. Verify there are requests in the system
4. Check browser console for errors

---

## Security Reminders

1. ✓ Always use HTTPS for logins
2. ✓ Don't share admin credentials
3. ✓ Regularly backup your database
4. ✓ Keep file permissions correct
5. ✓ Monitor error logs for issues
6. ✓ Delete `setup.php` after initial setup
7. ✓ Change default passwords regularly

---

## Getting Help

If you need help:

1. Check `/DEPLOYMENT_GUIDE.md` for detailed deployment instructions
2. Check `/PRE_DEPLOYMENT_CHECKLIST.md` for setup steps
3. Review error logs in InfinityFree control panel
4. Test locally first to isolate issues
5. Check browser console (F12) for JavaScript errors

---

## System Default Settings

| Setting | Value |
|---------|-------|
| Default Role | Employee (on registration) |
| Email Verification | Required for login |
| Session Timeout | PHP default (usually 24 min of inactivity) |
| File Upload Limit | Depends on server (usually 10MB) |
| HTTPS Required | Yes (after deployment) |

---

**Welcome to your Petty Cash System!**

Start by registering your admin account and inviting employees to use the system.

Deployment Date: _______________
Domain: _______________
Admin Email: _______________
