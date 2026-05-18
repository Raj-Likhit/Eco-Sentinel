# Quick Test Guide - ECO-SENTINEL Spike Simulation

## Prerequisites
- Backend running on port 3001
- Frontend running on port 7475
- Gmail SMTP configured with app password

## How to Test the Spike Simulation

### Step 1: Open Dashboard
1. Navigate to: http://localhost:7475/dashboard
2. You should see the forensic dashboard with 9 stations
3. Station "IDA PASHAMYLARAM CAAQMS" (s1) is selected by default

### Step 2: Trigger Spike Simulation
1. Click the **"SIMULATE SPIKE"** button in the top bar (amber colored)
2. You'll see a toast notification: "CRITICAL SPIKE DETECTED: Pashamylaram PM2.5 287.6 µg/m³"

### Step 3: Watch the Workflow
The system will automatically:
1. **Train Model** (toast: "Training model on 30 days of data...")
   - Takes ~1-2 seconds
   - Trains on 721 hourly data points
   
2. **Detect Anomaly** (toast: "Detecting anomaly with trained model...")
   - Takes ~1-2 seconds
   - Calculates Z-score: 16.62σ
   - Calculates accuracy: 98.41%
   
3. **Send Alert** (toast: "Generating report and notifying authorities...")
   - Takes ~2-3 seconds
   - Generates PDF report
   - Sends email to gillarohithchandra@gmail.com

### Step 4: Verify Results
After ~5-10 seconds, you should see:

#### In the Toast Notification:
```
✓ Alert sent to gillarohithchandra@gmail.com
  Case ID: ECO-{timestamp}
  Model Accuracy: 98.41%
```

#### In the Forensic Panel (Right Side):
- **SOURCE CONFIDENCE**: 99.9% (HIGH) - Red color
- **FORENSIC ACCURACY**: 98.41% - Red color with "HIGH CONFIDENCE" label
- **Description**: "Trained on 30 days of historical data with ML model"

#### In the Evidence Chain:
- ✓ WIND TRAJECTORY: WITHIN 5km UPWIND
- ✓ SATELLITE MATCH: SPECTRAL CONFIRMED
- ✓ CONCENTRATION: 287.6 µg/m³
- ✓ Z-SCORE ANOMALY: 16.62σ

#### In the Readings Grid:
- PM2.5: 287.6 µg/m³
- Z-SCORE: 16.62σ
- SOURCE: CPCB
- STATUS: CRITICAL

### Step 5: Check Email
1. Open Gmail inbox for gillarohithchandra@gmail.com
2. Look for email with subject: "CRITICAL POLLUTION ALERT"
3. Check for PDF attachment with case ID: ECO-{timestamp}

## Expected Values

### Model Training Output
```
Baseline Mean: 60.7 µg/m³
Baseline StdDev: 13.8 µg/m³
Data Points: 721 (30 days)
Training Period: 30 days
```

### Anomaly Detection Output
```
Z-Score: 16.62σ
Accuracy: 98.41%
Anomaly Type: CRITICAL
Threshold: 2.5σ
```

### Frontend Display
```
SOURCE CONFIDENCE: 99.9% (HIGH)
FORENSIC ACCURACY: 98.41%
PM2.5: 287.6 µg/m³
Z-SCORE: 16.62σ
```

## Troubleshooting

### Issue: "Email service connection failed"
**Solution**: 
1. Check backend .env file has correct SMTP credentials
2. Verify Gmail app password is correct (no spaces)
3. Ensure 2-Step Verification is enabled on Gmail account
4. Test with: `curl http://localhost:3001/api/email-alerts/test`

### Issue: "Failed to train model"
**Solution**:
1. Check backend is running on port 3001
2. Verify no errors in backend console
3. Check network connectivity

### Issue: Metrics not updating in ForensicPanel
**Solution**:
1. Hard refresh browser: Ctrl+Shift+R
2. Check browser console for errors
3. Verify frontend is running on port 7475

### Issue: "Cannot read properties of undefined (reading 'toFixed')"
**Solution**:
1. This error is fixed - accuracy is now returned as a number
2. Hard refresh browser to clear cache
3. Restart frontend server if needed

## API Endpoints for Manual Testing

### Test Email Configuration
```bash
curl http://localhost:3001/api/email-alerts/test
```

### Train Model
```bash
curl -X POST http://localhost:3001/api/email-alerts/train-model \
  -H "Content-Type: application/json" \
  -d '{"stationId":"s1","days":30}'
```

### Detect Anomaly
```bash
curl -X POST http://localhost:3001/api/email-alerts/detect-anomaly \
  -H "Content-Type: application/json" \
  -d '{"stationId":"s1","currentValue":287.6}'
```

### Send Critical Alert
```bash
curl -X POST http://localhost:3001/api/email-alerts/critical \
  -H "Content-Type: application/json" \
  -d '{
    "station": {
      "id": "s1",
      "name": "IDA PASHAMYLARAM CAAQMS",
      "source": "CPCB",
      "lat": 17.525,
      "lng": 78.215,
      "pm25": 287.6,
      "status": "CRITICAL",
      "zscore": 16.62
    },
    "timestamp": "2025-01-14T12:34:56.789Z"
  }'
```

## Key Features Verified

✓ Model trains on 30 days of historical data
✓ Z-score calculated correctly (16.62σ for 287.6 µg/m³)
✓ Model accuracy calculated from data quality (98.41%)
✓ Source confidence calculated from Z-score ratio (99.9%)
✓ Email sent automatically to authorities
✓ PDF report generated with all metrics
✓ Frontend displays dynamic metrics (not hardcoded)
✓ No manual buttons - fully automated workflow
✓ All metrics calculated from trained ML model

## Success Criteria

- [ ] Spike simulation triggered successfully
- [ ] Model trained on 30 days of data
- [ ] Z-score calculated: 16.62σ
- [ ] Model accuracy: 98.41%
- [ ] Source confidence: 99.9%
- [ ] Email sent to gillarohithchandra@gmail.com
- [ ] PDF report generated
- [ ] ForensicPanel displays all metrics
- [ ] No hardcoded values used
- [ ] Workflow fully automated
