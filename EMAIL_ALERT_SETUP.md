# Automated Email Alert System - Setup Guide

## Overview
The system automatically generates PDF reports and emails them to authorities when critical pollution spikes are detected.

## Architecture

```
Spike Detection (Frontend)
    ↓
POST /api/email-alerts/critical (Backend)
    ↓
Generate PDF Report (PDFKit)
    ↓
Send Email with Attachment (Nodemailer)
    ↓
Telangana Pollution Control Board
```

## Setup Instructions

### 1. Email Configuration

#### Option A: Gmail (Recommended for Testing)

1. **Enable 2-Factor Authentication** on your Gmail account
2. **Generate App Password**:
   - Go to Google Account → Security
   - Under "2-Step Verification", click "App passwords"
   - Select "Mail" and "Other (Custom name)"
   - Name it "ECO-SENTINEL"
   - Copy the 16-character password

3. **Update backend/.env**:
```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-16-char-app-password
SMTP_FROM=your-email@gmail.com
AUTHORITY_EMAIL=recipient@example.com
```

#### Option B: Other Email Providers

**Outlook/Hotmail**:
```env
SMTP_HOST=smtp-mail.outlook.com
SMTP_PORT=587
SMTP_SECURE=false
```

**Yahoo**:
```env
SMTP_HOST=smtp.mail.yahoo.com
SMTP_PORT=587
SMTP_SECURE=false
```

**Custom SMTP**:
```env
SMTP_HOST=your-smtp-server.com
SMTP_PORT=587
SMTP_SECURE=false
```

### 2. Install Dependencies

Backend dependencies are already installed:
- ✅ `nodemailer` - Email sending
- ✅ `pdfkit` - PDF generation
- ✅ `@types/nodemailer` - TypeScript types
- ✅ `@types/pdfkit` - TypeScript types

### 3. Start Backend Server

```bash
cd backend
npm run dev
```

The server will start on `http://localhost:3001`

### 4. Test Email Configuration

```bash
curl http://localhost:3001/api/email-alerts/test
```

Expected response:
```json
{
  "success": true,
  "message": "Email service is configured correctly",
  "config": {
    "host": "smtp.gmail.com",
    "port": "587",
    "from": "your-email@gmail.com",
    "to": "recipient@example.com"
  }
}
```

## Usage

### Automated Workflow

1. **Navigate to Dashboard**: `http://localhost:7475/dashboard`

2. **Click "SIMULATE SPIKE"** button

3. **Automated Process**:
   - ✅ Spike detected (PM2.5: 287.6 µg/m³)
   - ✅ Toast: "CRITICAL SPIKE DETECTED"
   - ✅ Toast: "Generating report and notifying authorities..."
   - ✅ Backend generates PDF report
   - ✅ Email sent with PDF attachment
   - ✅ Toast: "Alert sent to [email]. Case ID: ECO-[timestamp]"

### Manual Report Export

You can still manually export reports:
1. Select any CRITICAL station
2. Click "EXPORT PDF REPORT" button
3. Report downloads as `.txt` file (for manual review)

## Email Content

### Subject Line
```
🚨 CRITICAL POLLUTION ALERT - IDA PASHAMYLARAM CAAQMS - Case ECO-[timestamp]
```

### Email Body
- Professional HTML template with dark industrial theme
- Incident classification and case ID
- Station details with GPS coordinates
- Pollution metrics (PM2.5, Z-score)
- Forensic evidence chain (4 indicators)
- Attributed industrial source
- Recommended immediate actions (5 steps)
- Legal authority references

### PDF Attachment
- Filename: `ECO-SENTINEL-REPORT-ECO-[timestamp].pdf`
- Professional A4 format
- Complete forensic analysis
- Legal compliance information
- Ready for official submission

## API Endpoints

### POST /api/email-alerts/critical
Send critical pollution alert with PDF report

**Request**:
```json
{
  "station": {
    "id": "s1",
    "name": "IDA PASHAMYLARAM CAAQMS",
    "source": "CPCB",
    "lat": 17.525,
    "lng": 78.215,
    "pm25": 287.6,
    "status": "CRITICAL",
    "zscore": 6.8
  },
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Critical alert sent successfully",
  "caseId": "ECO-1705318200000",
  "recipient": "test@example.com"
}
```

### GET /api/email-alerts/test
Test email service configuration

**Response**:
```json
{
  "success": true,
  "message": "Email service is configured correctly",
  "config": {
    "host": "smtp.gmail.com",
    "port": "587",
    "from": "your-email@gmail.com",
    "to": "test@example.com"
  }
}
```

## Troubleshooting

### Error: "Email service connection failed"

**Solution 1**: Check Gmail App Password
- Ensure 2FA is enabled
- Generate new app password
- Use 16-character password (no spaces)

**Solution 2**: Check Firewall
```bash
# Test SMTP connection
telnet smtp.gmail.com 587
```

**Solution 3**: Enable "Less secure app access" (Not recommended)
- Only for testing with non-Gmail accounts

### Error: "Failed to send email"

**Check Backend Logs**:
```bash
cd backend
npm run dev
# Look for error messages in console
```

**Common Issues**:
- Invalid credentials
- Blocked by firewall
- SMTP server down
- Rate limiting (too many emails)

### Error: "Failed to send alert to authorities"

**Check Backend is Running**:
```bash
curl http://localhost:3001/api/email-alerts/test
```

**Check CORS**:
- Backend should allow `http://localhost:7475`
- Already configured in `backend/src/server.ts`

## Production Deployment

### Environment Variables

For production, use environment-specific values:

```env
# Production SMTP (use dedicated service)
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=your-sendgrid-api-key

# Official authority email
AUTHORITY_EMAIL=enforcement@tspcb.gov.in

# Backup CC emails (comma-separated)
CC_EMAILS=backup1@tspcb.gov.in,backup2@tspcb.gov.in
```

### Recommended Email Services

1. **SendGrid** (Recommended)
   - 100 emails/day free
   - Reliable delivery
   - Good analytics

2. **AWS SES**
   - $0.10 per 1000 emails
   - High deliverability
   - Requires verification

3. **Mailgun**
   - 5000 emails/month free
   - Easy setup
   - Good documentation

### Security Best Practices

1. **Never commit .env files**
   - Already in `.gitignore`
   - Use environment variables in production

2. **Use App Passwords**
   - Never use actual account passwords
   - Rotate passwords regularly

3. **Rate Limiting**
   - Implement rate limiting for alert endpoint
   - Prevent spam/abuse

4. **Email Verification**
   - Verify authority email addresses
   - Use SPF/DKIM/DMARC records

## Testing Checklist

- [ ] Backend server running on port 3001
- [ ] Email credentials configured in `.env`
- [ ] Test endpoint returns success
- [ ] Frontend can reach backend API
- [ ] Spike simulation triggers email
- [ ] Email received with PDF attachment
- [ ] PDF opens correctly
- [ ] Email HTML renders properly
- [ ] Case ID is unique
- [ ] Toast notifications appear

## Files Created/Modified

### Backend Files:
- ✅ `backend/src/services/emailService.ts` - Email sending logic
- ✅ `backend/src/utils/pdfGenerator.ts` - PDF generation
- ✅ `backend/src/routes/alerts.ts` - API endpoints
- ✅ `backend/src/types/pollution.ts` - TypeScript types
- ✅ `backend/src/server.ts` - Added alert routes
- ✅ `backend/.env` - Email configuration

### Frontend Files:
- ✅ `frontend/src/components/PremiumDashboard.tsx` - Automated alert sending

### Documentation:
- ✅ `EMAIL_ALERT_SETUP.md` - This file
- ✅ `test-spike-simulation.md` - Testing guide
- ✅ `SPIKE_SIMULATION_IMPLEMENTATION.md` - Technical docs

## Next Steps

1. **Configure Email Credentials**
   - Update `backend/.env` with your email settings
   - Test with `/api/email-alerts/test` endpoint

2. **Test the System**
   - Start backend: `cd backend && npm run dev`
   - Start frontend: `cd frontend && npm run dev`
   - Navigate to dashboard
   - Click "SIMULATE SPIKE"
   - Check your email inbox

3. **Production Setup**
   - Use dedicated email service (SendGrid/SES)
   - Update `AUTHORITY_EMAIL` to official address
   - Deploy backend with environment variables
   - Set up monitoring and logging

## Support

For issues or questions:
- Check backend console logs
- Test email configuration endpoint
- Verify SMTP credentials
- Check firewall settings
