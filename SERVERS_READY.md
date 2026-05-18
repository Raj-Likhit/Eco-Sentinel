# ✅ Servers Running - Ready to Test

## Server Status

### Backend ✅
- **URL**: http://localhost:3001
- **Status**: Running
- **Port**: 3001
- **Features**: Email alerts, PDF generation, API endpoints

### Frontend ✅
- **URL**: http://localhost:7475
- **Status**: Running
- **Port**: 7475
- **Features**: Dashboard, spike simulation, forensic analysis

## Next Steps

### 1. Configure Email (Required)

Edit `backend/.env` and update these 3 lines:

```env
SMTP_USER=your-gmail@gmail.com
SMTP_PASS=your-16-char-app-password
SMTP_FROM=your-gmail@gmail.com
```

**To get Gmail App Password**:
1. Go to https://myaccount.google.com/security
2. Enable 2-Step Verification
3. Click "App passwords"
4. Select Mail → Other (Custom name)
5. Name it "ECO-SENTINEL"
6. Copy the 16-character password

### 2. Test Email Configuration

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

### 3. Test the Full System

1. **Open Dashboard**: http://localhost:7475/dashboard
2. **Click "SIMULATE SPIKE"** button (amber, top-right)
3. **Watch the Process**:
   - Toast: "CRITICAL SPIKE DETECTED"
   - Toast: "Generating report and notifying authorities..."
   - Toast: "Alert sent to gillarohithchandra@gmail.com"
4. **Check Email**: gillarohithchandra@gmail.com inbox

## What Will Happen

When you click "SIMULATE SPIKE":

1. ✅ Frontend detects critical pollution spike
2. ✅ Shows loading toast
3. ✅ Sends request to backend
4. ✅ Backend generates PDF report
5. ✅ Backend sends email with PDF attachment
6. ✅ Frontend shows success toast with case ID
7. ✅ Email arrives at gillarohithchandra@gmail.com

## Email Content

**From**: Your configured Gmail  
**To**: gillarohithchandra@gmail.com  
**Subject**: 🚨 CRITICAL POLLUTION ALERT - IDA PASHAMYLARAM CAAQMS  

**Body**:
- Professional HTML with dark industrial theme
- Incident details and case ID
- Station information with GPS coordinates
- Pollution metrics (PM2.5: 287.6 µg/m³, Z-score: 6.8σ)
- Forensic evidence chain
- Attributed source (Patancheru Industrial)
- 5 recommended actions
- Legal authority references

**Attachment**: `ECO-SENTINEL-REPORT-ECO-[timestamp].pdf`

## Troubleshooting

### Backend won't start
```bash
# Kill process on port 3001
netstat -ano | findstr :3001
taskkill /F /PID [PID]

# Restart
cd backend
npm run dev
```

### Email not sending
- Check Gmail app password (16 chars, no spaces)
- Ensure 2FA is enabled
- Test endpoint: `curl http://localhost:3001/api/email-alerts/test`

### Frontend can't reach backend
- Ensure backend is running on port 3001
- Check browser console for CORS errors
- Verify both servers are running

## Files Ready

✅ Backend email service  
✅ PDF generator  
✅ API endpoints  
✅ Frontend integration  
✅ Automated workflow  
✅ Error handling  
✅ Toast notifications  

## Ready to Test! 🚀

Just configure the email credentials and you're good to go!
