# ECO-SENTINEL Test Commands

## System Status Check

### Check Backend
```powershell
Invoke-WebRequest -Uri "http://localhost:3001/api/email-alerts/test" -UseBasicParsing
```

Expected Response:
```json
{
  "success": true,
  "message": "Email service is configured correctly",
  "config": {
    "host": "smtp.gmail.com",
    "port": "587",
    "from": "likithraj021@gmail.com",
    "to": "gillarohithchandra@gmail.com"
  }
}
```

### Check Frontend
```powershell
Invoke-WebRequest -Uri "http://localhost:7475/dashboard" -UseBasicParsing
```

Expected: HTTP 200 status

## API Endpoint Tests

### 1. Train Model (30 days)

```powershell
$trainResponse = Invoke-WebRequest -Uri "http://localhost:3001/api/email-alerts/train-model" `
  -Method POST `
  -UseBasicParsing `
  -ContentType "application/json" `
  -Body '{"stationId":"s1","days":30}'

$trainResponse.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

Expected Response:
```json
{
  "success": true,
  "message": "Model trained successfully",
  "stationId": "s1",
  "metrics": {
    "baseline": {
      "mean": 60.7,
      "stdDev": 13.8,
      "min": 36.9,
      "max": 94.4,
      "median": 58.5,
      "q1": 50.8,
      "q3": 67.4
    },
    "dataPoints": 721,
    "trainingPeriodDays": 30
  }
}
```

### 2. Detect Anomaly (Spike: 287.6 µg/m³)

```powershell
$anomalyResponse = Invoke-WebRequest -Uri "http://localhost:3001/api/email-alerts/detect-anomaly" `
  -Method POST `
  -UseBasicParsing `
  -ContentType "application/json" `
  -Body '{"stationId":"s1","currentValue":287.6}'

$anomalyResponse.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

Expected Response:
```json
{
  "success": true,
  "stationId": "s1",
  "currentValue": 287.6,
  "baseline": {
    "mean": 60.5,
    "stdDev": 13.7
  },
  "anomaly": {
    "zscore": 16.62,
    "isPollutionEvent": true,
    "accuracy": 98.41,
    "threshold": 2.5,
    "anomalyType": "CRITICAL",
    "explanation": "Extreme pollution event detected. Reading is 16.6σ above baseline (60 µg/m³). Immediate investigation required."
  }
}
```

### 3. Send Critical Alert

```powershell
$alertBody = @{
    station = @{
        id = "s1"
        name = "IDA PASHAMYLARAM CAAQMS"
        source = "CPCB"
        lat = 17.525
        lng = 78.215
        pm25 = 287.6
        status = "CRITICAL"
        zscore = 16.62
    }
    timestamp = (Get-Date).ToUniversalTime().ToString("o")
} | ConvertTo-Json

$alertResponse = Invoke-WebRequest -Uri "http://localhost:3001/api/email-alerts/critical" `
  -Method POST `
  -UseBasicParsing `
  -ContentType "application/json" `
  -Body $alertBody

$alertResponse.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

Expected Response:
```json
{
  "success": true,
  "message": "Critical alert sent successfully",
  "caseId": "ECO-1779073717593",
  "recipient": "gillarohithchandra@gmail.com"
}
```

## Complete Workflow Test

### Run Full Spike Simulation

```powershell
# Step 1: Train Model
Write-Host "Step 1: Training model..."
$trainResponse = Invoke-WebRequest -Uri "http://localhost:3001/api/email-alerts/train-model" `
  -Method POST -UseBasicParsing -ContentType "application/json" `
  -Body '{"stationId":"s1","days":30}'
$trainData = $trainResponse.Content | ConvertFrom-Json
Write-Host "✓ Model trained"
Write-Host "  Mean: $($trainData.metrics.baseline.mean) µg/m³"
Write-Host "  StdDev: $($trainData.metrics.baseline.stdDev)"
Write-Host "  Data points: $($trainData.metrics.dataPoints)"

# Step 2: Detect Anomaly
Write-Host "`nStep 2: Detecting anomaly..."
$anomalyResponse = Invoke-WebRequest -Uri "http://localhost:3001/api/email-alerts/detect-anomaly" `
  -Method POST -UseBasicParsing -ContentType "application/json" `
  -Body '{"stationId":"s1","currentValue":287.6}'
$anomalyData = $anomalyResponse.Content | ConvertFrom-Json
Write-Host "✓ Anomaly detected"
Write-Host "  Z-Score: $($anomalyData.anomaly.zscore)σ"
Write-Host "  Accuracy: $($anomalyData.anomaly.accuracy)%"
Write-Host "  Type: $($anomalyData.anomaly.anomalyType)"

# Step 3: Send Alert
Write-Host "`nStep 3: Sending alert..."
$alertBody = @{
    station = @{
        id = "s1"
        name = "IDA PASHAMYLARAM CAAQMS"
        source = "CPCB"
        lat = 17.525
        lng = 78.215
        pm25 = 287.6
        status = "CRITICAL"
        zscore = $anomalyData.anomaly.zscore
    }
    timestamp = (Get-Date).ToUniversalTime().ToString("o")
} | ConvertTo-Json

$alertResponse = Invoke-WebRequest -Uri "http://localhost:3001/api/email-alerts/critical" `
  -Method POST -UseBasicParsing -ContentType "application/json" `
  -Body $alertBody
$alertData = $alertResponse.Content | ConvertFrom-Json
Write-Host "✓ Alert sent"
Write-Host "  Case ID: $($alertData.caseId)"
Write-Host "  Recipient: $($alertData.recipient)"

Write-Host "`n✓ Workflow completed successfully!"
```

## Frontend Test

### Manual Spike Simulation

1. Open browser: http://localhost:7475/dashboard
2. Click "SIMULATE SPIKE" button in top bar
3. Watch toasts for progress:
   - "CRITICAL SPIKE DETECTED"
   - "Training model on 30 days of data..."
   - "Detecting anomaly with trained model..."
   - "Generating report and notifying authorities..."
   - "Alert sent to gillarohithchandra@gmail.com"

4. Verify ForensicPanel displays:
   - SOURCE CONFIDENCE: 99.9% (HIGH)
   - FORENSIC ACCURACY: 98.41%
   - PM2.5: 287.6 µg/m³
   - Z-SCORE: 16.62σ

## Verification Checklist

### Backend Verification
- [ ] Model training returns 721 data points
- [ ] Baseline mean: 60.7 µg/m³
- [ ] Baseline stdDev: 13.8 µg/m³
- [ ] Z-score: 16.62σ
- [ ] Accuracy: 98.41%
- [ ] Anomaly type: CRITICAL
- [ ] Email sent successfully
- [ ] Case ID generated

### Frontend Verification
- [ ] Dashboard loads at http://localhost:7475/dashboard
- [ ] SIMULATE SPIKE button visible
- [ ] Spike simulation triggers workflow
- [ ] Toasts show progress
- [ ] ForensicPanel updates with metrics
- [ ] SOURCE CONFIDENCE: 99.9%
- [ ] FORENSIC ACCURACY: 98.41%
- [ ] Evidence chain displays all metrics

### Email Verification
- [ ] Email received at gillarohithchandra@gmail.com
- [ ] Subject: CRITICAL POLLUTION ALERT
- [ ] PDF attachment included
- [ ] Case ID in email
- [ ] Metrics in PDF report

## Expected Values

| Metric | Expected Value |
|--------|-----------------|
| Baseline Mean | 60.7 µg/m³ |
| Baseline StdDev | 13.8 µg/m³ |
| Data Points | 721 |
| Training Period | 30 days |
| Z-Score | 16.62σ |
| Model Accuracy | 98.41% |
| Source Confidence | 99.9% |
| Anomaly Type | CRITICAL |
| Threshold | 2.5σ |
| PM2.5 Spike | 287.6 µg/m³ |

## Troubleshooting

### Backend Not Responding
```powershell
# Check if port 3001 is in use
Get-NetTCPConnection -LocalPort 3001 -ErrorAction SilentlyContinue

# Restart backend
# Kill process and restart npm run dev
```

### Frontend Not Responding
```powershell
# Check if port 7475 is in use
Get-NetTCPConnection -LocalPort 7475 -ErrorAction SilentlyContinue

# Hard refresh browser: Ctrl+Shift+R
```

### Email Not Sending
```powershell
# Test email configuration
Invoke-WebRequest -Uri "http://localhost:3001/api/email-alerts/test" -UseBasicParsing

# Check backend logs for SMTP errors
# Verify Gmail app password is correct (no spaces)
# Ensure 2-Step Verification is enabled
```

### Metrics Not Updating
```powershell
# Hard refresh browser: Ctrl+Shift+R
# Check browser console for errors (F12)
# Verify backend is returning numeric accuracy (not string)
```

## Success Criteria

✓ All API endpoints respond with correct data
✓ Model trains on 30 days of data
✓ Z-score calculated correctly (16.62σ)
✓ Model accuracy calculated (98.41%)
✓ Source confidence calculated (99.9%)
✓ Email sent to authorities
✓ PDF report generated
✓ Frontend displays all metrics
✓ No hardcoded values used
✓ Workflow fully automated
