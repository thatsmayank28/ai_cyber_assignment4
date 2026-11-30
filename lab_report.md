# Lab 4 Report – Explainable and Privacy-Aware AI Threat Alert

**Course:** ENSP355 AI in Cyber Security · **COs:** CO2, CO5 · **Marks:** 50
**Name / Roll No. / Section:** _fill in_

**Model:** `DecisionTreeClassifier(max_depth=2, random_state=42)` trained on `data/login_activity.csv` (38 records, training accuracy 0.974).
Features: `failed_logins`, `login_hour`, `new_device`, `download_mb`.

## Q1. Baseline predictions with confidence

| Account | IP | failed_logins | login_hour | new_device | download_mb | Prediction | Confidence |
|---|---|---|---|---|---|---|---|
| ACC-1001 | 192.168.10.24 | 0 | 10 | 0 | 40 | Normal | 1.000 |
| ACC-1002 | 10.0.4.18 | 7 | 2 | 1 | 150 | Suspicious | 1.000 |
| ACC-1003 | 172.16.8.90 | 1 | 15 | 0 | 720 | Suspicious | 0.667 |
| ACC-1004 | 192.168.20.11 | 4 | 23 | 1 | 400 | Suspicious | 1.000 |
| ACC-1005 | 10.1.1.9 | 2 | 9 | 0 | 80 | Normal | 1.000 |

**Lowest confidence:** ACC-1003 (0.667).
**Confidence is not certainty:** it is only the share of training records in the tree leaf with the predicted class (2 of 3 here), not proof that the login is malicious.

## Q2. Feature importance

| Feature | Importance |
|---|---|
| failed_logins | 0.856 |
| download_mb | 0.144 |
| login_hour | 0.000 |
| new_device | 0.000 |

1. **failed_logins** – the first and strongest split; more than 3 failed logins is almost always Suspicious.
2. **download_mb** – very large downloads (over ~625 MB) help separate the remaining suspicious cases.
3. **login_hour** – unused by the shallow tree (importance 0).

**Caution:** importance does not prove causation, and 0 does not mean "harmless".

## Q3. Sensitivity test (ACC-1005, only `failed_logins` changed)

| Case | failed_logins | login_hour | new_device | download_mb | Prediction | Confidence |
|---|---|---|---|---|---|---|
| Baseline | 2 | 9 | 0 | 80 | Normal | 1.0 |
| Changed | 8 | 9 | 0 | 80 | Suspicious | 1.0 |

- Exactly one feature changed (2 → 8).
- The decision flipped, so the model is very sensitive to `failed_logins`.
- Sweeping 0–10 shows the flip happens between 3 and 4 (split at 3.5): a sharp threshold, typical of a decision tree.
- It agrees with the importance ranking; decisions near the threshold deserve analyst review.

## Q4. Masking and rules

| Masked account | Masked IP | Prediction | Confidence |
|---|---|---|---|
| ACC-***01 | 192.168.xxx.xxx | Normal | 1.000 |
| ACC-***02 | 10.0.xxx.xxx | Suspicious | 1.000 |
| ACC-***03 | 172.16.xxx.xxx | Suspicious | 0.667 |
| ACC-***04 | 192.168.xxx.xxx | Suspicious | 1.000 |
| ACC-***05 | 10.1.xxx.xxx | Normal | 1.000 |

Rules: (1) mask identifiers before display or export; (2) use sanitized data in classroom notebooks; (3) restrict access to unmasked records; (4) require human review for high-risk action.
Evidence: the final alert table and `Lab4_Final_Alerts.csv` contain only masked columns.

## Q5. Final alert

| Account | Prediction | Conf. | Severity | Reason | Action | Human review |
|---|---|---|---|---|---|---|
| ACC-***01 | Normal | 1.000 | Low | no strong warning | Continue normal monitoring. | No |
| ACC-***02 | Suspicious | 1.000 | High | many failed logins, new device, unusual login time | Verify, contain if required, and report. | Yes |
| ACC-***03 | Suspicious | 0.667 | High | large data download | Verify, contain if required, and report. | Yes |
| ACC-***04 | Suspicious | 1.000 | High | new device, unusual login time | Verify, contain if required, and report. | Yes |
| ACC-***05 | Normal | 1.000 | Low | no strong warning | Continue normal monitoring. | No |

**Human-review condition:** Yes when severity is High (Suspicious) or Medium (confidence < 0.70). The prototype only recommends; it never blocks accounts.
**Limitation:** tiny training data, and the alert reasons use fixed thresholds separate from the model.

## Conclusion

The lab turned a simple Decision Tree into a more accountable alert. Confidence showed certainty levels (lowest 0.667), feature importance showed `failed_logins` dominates, and a controlled test flipped ACC-1005 from Normal to Suspicious. Masking reduced unnecessary exposure, and the final alert gives severity, reason, action and human-review status. Explanations help analysts verify decisions but are not proof, so humans remain responsible.

## Likely viva questions

1. **Why does an alert need a reason?** So an analyst can verify it, trust it and take responsibility.
2. **Confidence vs. accuracy?** Confidence is per prediction; accuracy is over many predictions.
3. **Why is importance not causation?** It describes how the model split this data, not real-world cause and effect.
4. **Why mask data?** Show only the minimum needed to reduce disclosure risk.
5. **Why not auto-block accounts?** False positives could lock out legitimate users; high-impact actions need human review.
