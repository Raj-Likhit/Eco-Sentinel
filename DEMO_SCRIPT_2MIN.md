# Eco-Sentinel 2-Minute Demo Script

## Timing: ~120 seconds total

---

## [0:00-0:10] OPENING & HOMEPAGE

**SCRIPT:**
"Hi, I'm showing you Eco-Sentinel, an AI-powered environmental forensics platform that detects industrial pollution sources in real-time. Instead of just seeing pollution spikes on a dashboard, we identify exactly who's causing them and send enforcement teams actionable intelligence within minutes."

**SCREENSHARE CUE:**
- Show homepage at `http://localhost:3000`
- Highlight the hero section: "Detect. Trace. Shut It Down."
- Scroll down slightly to show the 4-step forensic loop (Detect → Trace → Verify → Enforce)
- Keep on homepage for ~8 seconds

---

## [0:10-0:25] NAVIGATE TO DASHBOARD

**SCRIPT:**
"Let me show you the command center. This is our forensic dashboard where we monitor 9 sensor stations across Hyderabad in real-time. Each station feeds us PM2.5 data, and we're constantly analyzing for anomalies."

**SCREENSHARE CUE:**
- Click "Enter Command Surface" button
- Wait for dashboard to load (~2-3 seconds)
- Show the full dashboard layout:
  - Left sidebar with station feed (sorted by severity)
  - Center map showing Hyderabad with 9 colored markers
  - Right panel showing forensic analysis
- Pause for ~3 seconds to let viewers see the layout

---

## [0:25-0:45] EXPLAIN THE INTERFACE

**SCRIPT:**
"On the left, we have our station feed sorted by pollution severity. The map in the center shows all 9 monitoring stations color-coded by status—green for normal, orange for warning, red for critical. The red zones are industrial clusters we're tracking. On the right, we have our forensic analysis panel showing the chain of evidence."

**SCREENSHARE CUE:**
- Point to left sidebar: "Station Feed" section
  - Show the list of stations with PM2.5 values
  - Highlight the top station (IDA PASHAMYLARAM) in red
- Pan to center map:
  - Show the 9 colored markers
  - Show the 4 red dashed circles (industrial zones)
  - Show wind vector indicator (top-left of map)
- Point to right panel:
  - Show "FORENSIC ANALYSIS" header
  - Show the metrics: Source Confidence, Forensic Accuracy, Z-Score
  - Show the chain of evidence section
- Total time: ~15 seconds

---

## [0:45-1:15] TRIGGER THE SPIKE SIMULATION

**SCRIPT:**
"Now, here's where it gets interesting. Watch what happens when a critical pollution spike occurs. I'm going to trigger a simulation that mimics a real industrial emission event."

**SCREENSHARE CUE:**
- Look at the top bar of the dashboard
- Locate the red pulsing "⚠ SIMULATE SPIKE" button (top-right area)
- **CLICK IT**
- Wait for the toast notification to appear (should say "CRITICAL SPIKE DETECTED")
- Show the spike notification for ~2 seconds
- Watch as the system automatically:
  1. Updates the station data (PM2.5 jumps to 287.6 µg/m³)
  2. Shows "Training model on 30 days of data..." toast
  3. Analyzes the anomaly
  4. Calculates Z-score and accuracy
  5. Sends email alert (show toast: "Alert sent to authorities")
- Total time: ~20 seconds (let the automation run)

---

## [1:15-1:35] SHOW THE RESULTS

**SCRIPT:**
"The system just did something remarkable. It trained a machine learning model on 30 days of historical data, detected this as a 6.8 sigma anomaly—that's statistically impossible under normal conditions. It calculated 98.4% forensic accuracy and automatically sent a PDF report with satellite imagery and wind trajectory analysis to enforcement authorities."

**SCREENSHARE CUE:**
- Show the updated dashboard:
  - Station now shows PM2.5: 287.6 µg/m³ (CRITICAL)
  - Z-Score shows 6.8σ
  - Forensic panel shows:
    - SOURCE CONFIDENCE: 99.9%
    - FORENSIC ACCURACY: 98.4%
  - Chain of evidence section shows analysis results
- Point to the metrics and explain:
  - "This Z-score means it's 6.8 standard deviations from normal"
  - "99.9% confidence this is a real emission event"
  - "98.4% accuracy from our ML model trained on 30 days of data"
- Total time: ~15 seconds

---

## [1:35-1:50] SHOW THEME TOGGLE & TECHNICAL POLISH

**SCRIPT:**
"The platform is built for real-world use by enforcement teams working in different lighting conditions. We have a dark mode for night operations and a light mode for daytime fieldwork. Let me quickly show you the theme toggle."

**SCREENSHARE CUE:**
- Look at the top-right corner of the navbar
- Click the sun/moon icon (theme toggle)
- Watch the entire interface switch to light mode:
  - Background changes to soft blue-gray
  - Text becomes dark navy
  - Map tiles switch to light CartoDB style
  - All components adapt instantly
- Click again to switch back to dark mode
- Total time: ~8 seconds

---

## [1:50-2:00] CLOSING

**SCRIPT:**
"Eco-Sentinel transforms environmental enforcement from reactive to proactive. Instead of waiting for public complaints, authorities now get forensic evidence, satellite confirmation, and wind trajectory analysis—all within minutes. This is how we turn pollution detection into enforcement action."

**SCREENSHARE CUE:**
- Show the full dashboard one more time
- Optionally scroll through the station feed to show all 9 stations
- End on the forensic panel showing the analysis results
- Total time: ~10 seconds

---

## TECHNICAL NOTES FOR DEMO

### Pre-Demo Checklist
- [ ] Backend server running on port 3001
- [ ] Frontend running on port 3000
- [ ] Python GEE service running on port 5000 (optional, system falls back gracefully)
- [ ] Email service configured (alerts will send to gillarohithchandra@gmail.com)
- [ ] Dashboard loads without errors
- [ ] Spike button is visible and pulsing red

### Timing Breakdown
- Opening & Homepage: 10 sec
- Navigate to Dashboard: 15 sec
- Explain Interface: 15 sec
- Trigger Spike: 20 sec
- Show Results: 15 sec
- Theme Toggle: 8 sec
- Closing: 10 sec
- **Total: ~93 seconds** (leaves ~27 seconds buffer for loading/transitions)

### Key Points to Emphasize
1. **Real-time Detection**: 9 sensor stations feeding live data
2. **AI-Powered Analysis**: ML model trained on 30 days of historical data
3. **Forensic Evidence**: Z-score, satellite imagery, wind trajectory
4. **Automation**: Entire workflow from detection to alert is automatic
5. **Accuracy**: 98.4% forensic accuracy, 99.9% source confidence
6. **Professional Design**: Dark mode for night ops, light mode for day ops

### If Something Goes Wrong
- **Dashboard won't load**: Refresh the page (Ctrl+R)
- **Spike button doesn't work**: Check backend is running on port 3001
- **Email not sending**: System still shows the alert in UI, just won't send email
- **Map not loading**: System falls back to heuristic analysis, still shows results
- **Theme toggle not working**: Refresh page, theme should persist

### Demo Flow Summary
1. Show the problem (pollution detection)
2. Show the solution (forensic dashboard)
3. Show it in action (spike simulation)
4. Show the results (ML analysis + accuracy)
5. Show the polish (theme system)
6. Emphasize the impact (enforcement action)

---

## SCRIPT DELIVERY TIPS

- **Speak naturally**: Don't rush through the script
- **Pause for effect**: Let the automation run, don't talk over it
- **Point and click**: Use cursor to guide viewer attention
- **Emphasize numbers**: "6.8 sigma", "98.4% accuracy", "99.9% confidence"
- **Tell the story**: This is about enforcement, not just data
- **End strong**: "This is how we turn pollution detection into enforcement action"

---

## ALTERNATIVE SHORTER VERSION (90 seconds)

If you need to cut time, skip the theme toggle section and go straight from "Show Results" to "Closing". This saves ~8 seconds and keeps the core demo intact.
