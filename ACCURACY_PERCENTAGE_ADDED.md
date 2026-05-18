# ✅ Accuracy Percentage Display Added

## What's New

The forensic panel now displays a prominent **Forensic Accuracy Percentage** showing the confidence level of the source attribution.

## Display Features

### Accuracy Box
- **Large percentage display** (28px font)
- **Color-coded** based on confidence level:
  - 🔴 Red (80%+): HIGH CONFIDENCE
  - 🟡 Amber (65-79%): MEDIUM CONFIDENCE
  - 🟢 Green (<65%): LOW CONFIDENCE

### Confidence Levels
- **HIGH CONFIDENCE** (80%+): Strong evidence from all indicators
- **MEDIUM CONFIDENCE** (65-79%): Good evidence but some uncertainty
- **LOW CONFIDENCE** (<65%): Limited evidence, needs verification

### What It's Based On
The accuracy percentage is calculated from:
1. ✅ Wind trajectory analysis
2. ✅ Satellite spectral data
3. ✅ Pollution concentration levels
4. ✅ Statistical anomalies (Z-scores)

## Example Display

When you click on a CRITICAL station, you'll see:

```
┌─────────────────────────────────────┐
│ FORENSIC ACCURACY                   │
│                                     │
│ 89%  HIGH CONFIDENCE                │
│                                     │
│ Based on wind trajectory, satellite │
│ data, concentration levels, and     │
│ statistical anomalies               │
└─────────────────────────────────────┘
```

## For Spike Simulation

When you click "SIMULATE SPIKE":
- **Accuracy**: 89% (HIGH CONFIDENCE)
- **Reason**: All 4 evidence indicators are active
- **Attribution**: PATANCHERU INDUSTRIAL (4.8km upwind)

## Technical Details

The accuracy is calculated in the ForensicPanel component based on:
- Station status (CRITICAL = higher confidence)
- Evidence chain completeness
- Z-score anomaly strength
- Wind trajectory match

## Files Modified

✅ `frontend/src/components/forensic/ForensicPanel.tsx`
- Added accuracy percentage display box
- Color-coded confidence levels
- Explanation of calculation basis

## Visual Hierarchy

1. **Source Confidence** (small meter at top)
2. **Forensic Accuracy** (large percentage box - NEW)
3. **Evidence Chain** (4 indicators below)
4. **Attribution** (source details)

---

The accuracy percentage is now prominently displayed in the forensic analysis panel!
