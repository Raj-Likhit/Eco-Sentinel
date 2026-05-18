# Quick Start Guide - Email Alert Testing

## Current Configuration

**Recipient Email**: `gillarohithchandra@gmail.com`

Reports will be automatically sent to this email when critical pollution spikes are detected.

## Setup Steps (5 minutes)

### Step 1: Configure Your Sender Email

You need to set up a Gmail account to **send** the emails. This can be any Gmail account you have access to.

1. **Open** `backend/.env` file

2. **Update these lines** with your Gmail credentials:
   ```env
   SMTP_USER=your-email@gmail.com
   SMTP_PASS=your-16-char-app-password
   SMTP_FROM=your-email@gmail.com
   ```

3. **Generate Gmail App Password**:
   - Go to https://myaccount.google.com/security
   - Enable "2-Step Verification" if not already enabled
   - Click "App passwords" (under 2-Step Verification)
   - Select "Mail" and "Other (Custom name)"
   - Name it "ECO-SENTINEL"
   - Copy the 16-character password (format: xxxx xxxx xxxx xxxx)
   - Paste it into `SMTP_PASS` (remove spaces)

### Step 2: Start Backend Server

```bash
cd backend
npm run dev
```

Wait for: `Eco-Sentinel backend running on port 3001`

### Step 3: Test Email Configuration

Open a new terminal and run:

```bash
curl http://localhost:3001/api/email-alerts/test
```

**Expected Response**:
```json
{
  "success": true,
  "message": "Email service is configured correctly",
  "config": {
    "host": "smtp.gmail.com",
    "port": "587",
    "from": "your-email@gmail.com",
    "to": "gillarohithchandra@gmail.com"
  }
}
```

If you see `"success": true`, you're ready to test!

### Step 4: Test the Full System

1. **Ensure frontend is running**:
   ```bash
   cd frontend
   npm run dev
   ```

2. **Open Dashboard**: http://localhost:7475/dashboard

3. **Click "SIMULATE SPIKE"** button (amber button in top-right of "Chain of Evidence" panel)

4. **Watch the Process**:
   - Toast: "CRITICAL SPIKE DETECTED: Pashamylaram PM2.5 287.6 µg/m³"
   - Toast: "Generating report and notifying authorities..."
   - Toast: "Alert sent to gillarohithchandra@gmail.com. Case ID: ECO-[timestamp]"

5. **Check Email**: `gillarohithchandra@gmail.com` inbox
   - Subject: 🚨 CRITICAL POLLUTION ALERT - IDA PASHAMYLARAM CAAQMS
   - Professional HTML email with forensic analysis
   - PDF attachment: `ECO-SENTINEL-REPORT-ECO-[timestamp].pdf`

## Example .env Configuration

```env
# Your existing configuration
GOOGLE_GENAI_API_KEY=AIzaSyD0ggCTlJDzrHnxj9aeVLOo38Rdg-uhuOA
OPENAQ_API_KEY=0a9eefb1751142fe0266133ada4f0c18875725e2f2484cb7e9ba05dd8a9931bc
SUPABASE_URL=https://dosjlnhdjascoygdizuv.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
PORT=3001
PURPLEAIR_API_KEY=3E7418B7-51DD-11F1-B596-4201AC1DC123
CPCB_API_KEY=YOUR_CPCB_KEY
SAFAR_API_KEY=YOUR_SAFAR_KEY

# Email Configuration (UPDATE THESE)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-sender-email@gmail.com          # ← Your Gmail
SMTP_PASS=abcd efgh ijkl mnop                  # ← Your App Password (16 chars)
SMTP_FROM=your-sender-email@gmail.com          # ← Same as SMTP_USER
AUTHORITY_EMAIL=gillarohithchandra@gmail.com   # ← Already configured ✓
```

## Troubleshooting

### Backend Won't Start

**Error**: "address already in use :::3001"

**Solution**:
```bash
# Windows
netstat -ano | findstr :3001
taskkill /F /PID [PID_NUMBER]

# Then restart
cd backend
npm run dev
```

### Email Not Sending

**Check 1**: Verify app password is correct (16 characters, no spaces)

**Check 2**: Ensure 2FA is enabled on your Gmail account

**Check 3**: Check backend console for error messages

**Check 4**: Test configuration endpoint:
```bash
curl http://localhost:3001/api/email-alerts/test
```

### Frontend Can't Reach Backend

**Check 1**: Ensure backend is running on port 3001

**Check 2**: Check browser console for CORS errors

**Check 3**: Verify backend URL in frontend code:
```typescript
// Should be: http://localhost:3001/api/email-alerts/critical
```

## What You'll Receive

### Email Preview

**From**: ECO-SENTINEL Alert System <your-email@gmail.com>  
**To**: gillarohithchandra@gmail.com  
**Subject**: 🚨 CRITICAL POLLUTION ALERT - IDA PASHAMYLARAM CAAQMS - Case ECO-1705318200000

**Body**: Professional HTML email with:
- Critical alert badge
- Incident details (Case ID, timestamp, status)
- Station information (name, GPS coordinates, data source)
- Pollution metrics (PM2.5: 287.6 µg/m³, Z-score: 6.8σ)
- Forensic evidence chain (4 indicators with green checkmarks)
- Attributed source (Patancheru Industrial, 4.8km upwind)
- 5 recommended immediate actions
- Legal authority references

**Attachment**: `ECO-SENTINEL-REPORT-ECO-[timestamp].pdf`
- Professional A4 format
- Complete forensic analysis
- Ready for official submission to authorities

## Testing Checklist

- [ ] Backend .env configured with sender email credentials
- [ ] Backend server running on port 3001
- [ ] Test endpoint returns success
- [ ] Frontend server running on port 7475
- [ ] Dashboard loads successfully
- [ ] "SIMULATE SPIKE" button visible
- [ ] Click button triggers spike detection
- [ ] Loading toast appears
- [ ] Success toast shows case ID
- [ ] Email received at gillarohithchandra@gmail.com
- [ ] Email HTML renders correctly
- [ ] PDF attachment opens successfully

## Next Steps After Testing

Once you've confirmed the system works:

1. **For Production**: Replace sender email with official organization email
2. **For Authorities**: Update `AUTHORITY_EMAIL` to official TSPCB email
3. **For Scale**: Consider using SendGrid or AWS SES for better deliverability
4. **For Monitoring**: Add logging and alerting for failed email sends

## Support

If you encounter any issues:
1. Check backend console logs for errors
2. Test email configuration endpoint
3. Verify Gmail app password is correct
4. Ensure both servers are running
5. Check browser console for frontend errors

---

**Ready to test!** Just update the sender email credentials in `backend/.env` and you're good to go! 🚀
