# Network Security Audit Checklist

> Maintained by: nvtuan89 | Last updated: 2026-06-01

---

## 🔥 Firewall
- [ ] Review all inbound/outbound rules
- [ ] Check for overly permissive rules (ANY/ANY)
- [ ] Verify logging is enabled on all interfaces
- [ ] Confirm unused ports are blocked
- [ ] Check for shadow/legacy rules that are no longer needed

---

## 🔐 Access Control
- [ ] Confirm MFA is enforced for all admin accounts
- [ ] Review privileged access list (least privilege principle)
- [ ] Check for unused accounts (inactive > 90 days)
- [ ] Verify shared/generic accounts are disabled
- [ ] Review SSH key access — remove expired or unknown keys

---

## 🛡️ Vulnerability Management
- [ ] Latest vulnerability scan results reviewed
- [ ] Critical CVEs patched within SLA (≤ 7 days)
- [ ] High CVEs patched within SLA (≤ 30 days)
- [ ] Confirm patch management policy is up to date
- [ ] End-of-life (EOL) software identified and flagged

---

## 📡 Network Segmentation
- [ ] VLANs properly segmented (users, servers, OT/IoT)
- [ ] No unauthorized cross-VLAN traffic permitted
- [ ] DMZ correctly isolates public-facing services
- [ ] Inter-segment traffic filtered through firewall/IPS

---

## 📋 Logging & Monitoring
- [ ] SIEM receiving logs from all critical devices
- [ ] Alerts configured for brute-force / anomalous login
- [ ] Log retention meets compliance requirements (≥ 90 days)
- [ ] NTP synchronized across all devices for log correlation

---

## ✅ Compliance Notes
| Item | Status | Remarks |
|------|--------|---------|
| Firewall review | ⬜ Pending | |
| Access control review | ⬜ Pending | |
| Vulnerability scan | ⬜ Pending | |
| Network segmentation | ⬜ Pending | |
| Logging review | ⬜ Pending | |

---

*Update the Status column with: ✅ Done / ⚠️ In Progress / ❌ Failed*
