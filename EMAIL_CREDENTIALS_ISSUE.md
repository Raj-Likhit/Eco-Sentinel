# Email Credentials Issue - Fix Required

## Current Status

The backend is now correctly loading the email credentials from `.env`, but Gmail is rejecting them with:

```
Error: Invalid login: 535-5.7.8 Username and Password not accepted
```

This means the **app password is incorrect or expired**.

## What to Do

### Step 1: Verify the App Password

The app password you provided might be:
- ❌ Incorrect (typo or wrong password)
- ❌ Expired (Gmail app passwords can expire)
- ❌ Not generated correctly

### Step 2: Generate a New App Password

1. **Go to**: https://myaccount.google.com/security

2. **Sign in** with your Gmail account (likithraj021@gmail.com)

3. **Enable 2-Step Verification** (if not already enabled):
   - Click "2-Step Verification"
   - Follow the steps to enable it

4. **Generate New App Password**:
   - Go back to Security page
   - Click "App passwords" (appears after 2FA is enabled)
   - Select "Mail" and "Other (Custom name)"
   - Name it "ECO-SENTINEL"
   - Google will generate a 16-character password like: `abcd efgh ijkl mnop`

5. **Copy the password** (without spaces)

### Step 3: Update backend/.env

Replace the current password with the new one:

```env
SMTP_USER=likithraj021@gmail.com
SMTP_PASS=abcdefghijklmnop
SMTP_FROM=likithraj021@gmail.com
AUTHORITY_EMAIL=gillarohithchandra@gmail.com
```

**Important**: Remove any spaces from the password!

### Step 4: Restart Backend

The backend will automatically restart and pick up the new credentials.

### Step 5: Test Again

```bash
curl http://localhost:3001/api/email-alerts/test
```

Should return:
```json
{
  "success": true,
  "message": "Email service is configured correctly"
}
```

## Troubleshooting

### "App passwords" option not showing

- Make sure 2-Step Verification is **enabled**
- Wait a few minutes after enabling 2FA
- Try refreshing the page

### Still getting "Username and Password not accepted"

- Double-check the password has no spaces
- Make sure you copied the entire 16-character password
- Try generating a new app password
- Check that you're using the correct Gmail account

### "Less secure app access" error

- Gmail no longer supports "Less secure app access"
- You must use an App Password instead

## Current Configuration

**Sender Email**: likithraj021@gmail.com  
**Recipient Email**: gillarohithchandra@gmail.com  
**SMTP Server**: smtp.gmail.com:587

Once you update the app password, the system will work perfectly!

---

**Need help?** Make sure:
1. ✅ 2-Step Verification is enabled
2. ✅ App password is generated (16 characters)
3. ✅ Password has no spaces
4. ✅ Backend is restarted
