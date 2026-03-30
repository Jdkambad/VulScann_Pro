# 🚀 VulnScan Pro - Quick Start Guide

## ⚡ 5-Minute Setup

### Step 1: Install Requirements
```bash
# Install Python packages
pip install -r requirements.txt

# Make sure you have these tools (or the app will use mock data):
nmap --version          # Port scanning
nuclei -version        # Vulnerability scanning
subfinder -version     # Subdomain enumeration
```

### Step 2: Start Backend
```bash
python app.py
# Backend runs on: http://localhost:5000
```

### Step 3: Open Dashboard
```bash
# Option 1: Standalone HTML (No build tools needed!)
open dashboard.html

# Option 2: React Component
npm install
npm run dev
```

---

## 📱 Using the Dashboard

### 1. Enter Target
```
example.com
192.168.1.1
api.target.com
```

### 2. Click "Start Scan"
- Backend automatically runs Nmap, Nuclei, and Subfinder
- Real-time status updates
- Runs in background (no page refresh needed)

### 3. Review Results
| Tab | Shows |
|-----|-------|
| **Ports** | Open ports, protocols, services |
| **Vulnerabilities** | CVE details, severity, CVSS scores |
| **Subdomains** | Discovered subdomains |
| **Analytics** | Pie charts, risk statistics |

### 4. Export Report
Click "📄 Export PDF Report" to download findings

---

## 🎯 Key Features

### Risk Assessment
```
Risk Level: Critical / High / Medium / Low
Risk Score: 0-10 (calculated from vulnerabilities)
```

### Vulnerability Severity
```
🔴 CRITICAL  → CVSS 9.0
🟠 HIGH      → CVSS 7.5
🟡 MEDIUM    → CVSS 5.0
🟢 LOW       → CVSS 2.5
🔵 INFO      → CVSS 1.0
```

### Real-time Updates
- Scans run in background
- Status updates every second
- Results display as they complete

---

## 🛠️ API Endpoints

### Start Scan
```bash
curl -X POST http://localhost:5000/api/scan \
  -H "Content-Type: application/json" \
  -d '{"target": "example.com"}'
```

### Get Results
```bash
curl http://localhost:5000/api/scan/{scan_id}
```

### Download Report
```bash
curl http://localhost:5000/api/report/{scan_id} > report.pdf
```

---

## 🐳 Docker Setup (Optional)

### With Docker Compose (Easiest)
```bash
docker-compose up
# Access at http://localhost
```

### Manual Docker
```bash
docker build -t vulnscan-pro .
docker run -p 5000:5000 -p 8080:8080 vulnscan-pro
```

---

## 📊 Output Examples

### Scan Result Structure
```json
{
  "scan_id": "a1b2c3d4",
  "target": "example.com",
  "timestamp": "2024-01-15T10:30:00",
  "risk_assessment": {
    "level": "High",
    "score": 7.5,
    "color": "#f97316"
  },
  "ports": [
    {
      "port": 22,
      "protocol": "tcp",
      "state": "open",
      "service": "ssh"
    }
  ],
  "vulnerabilities": [
    {
      "id": "cve-2021-1234",
      "name": "SQL Injection",
      "severity": "critical",
      "cvss_score": 9.0,
      "description": "..."
    }
  ],
  "subdomains": [
    {"domain": "api.example.com"}
  ]
}
```

---

## 🔒 Important Notes

### CORS
- Backend on port 5000
- Frontend on port 3000 (React) or file:// (HTML)
- CORS enabled by default

### Mock Data
If tools aren't installed:
- Nmap returns sample ports
- Nuclei returns sample vulnerabilities
- Subfinder returns sample subdomains
- Perfect for testing!

### Production Checklist
- [ ] Install security tools (Nmap, Nuclei, Subfinder)
- [ ] Add authentication
- [ ] Enable HTTPS
- [ ] Configure rate limiting
- [ ] Set up logging
- [ ] Use environment variables
- [ ] Validate all inputs
- [ ] Implement scan queue limits

---

## ❓ FAQ

**Q: Can I scan without installing tools?**
A: Yes! Dashboard uses mock data automatically.

**Q: How long do scans take?**
A: 30 seconds to 5 minutes depending on target size.

**Q: Can I scan multiple targets?**
A: Currently sequential. Modify threading for parallel scans.

**Q: Where are reports stored?**
A: In the `/reports` directory. Customize in app.py

**Q: Can I use this for external targets?**
A: Yes! Add firewall rules and rate limiting in production.

---

## 🐛 Troubleshooting

### "Module not found" Error
```bash
pip install -r requirements.txt
```

### "Connection refused" on Frontend
```bash
# Check backend is running
curl http://localhost:5000/api/health

# Start if not running
python app.py
```

### Slow Scans
```python
# In app.py, modify:
# Change '--top-ports', '1000' to smaller range
# Change nuclei severity filter
# Increase timeouts
```

### CORS Error
```bash
# Make sure backend is running
# Check browser console for actual error
# Verify API_URL in dashboard
```

---

## 📚 File Structure

```
vulnscan-pro/
├── app.py                      # Flask backend (300 lines)
├── dashboard.html              # Standalone frontend (500 lines)
├── VulnerabilityDashboard.jsx  # React component (400 lines)
├── requirements.txt            # Python dependencies
├── package.json               # React dependencies
├── docker-compose.yml         # Multi-container setup
├── Dockerfile                 # Container image
├── nginx.conf                 # Reverse proxy config
└── README.md                  # Full documentation
```

---

## 🎓 Learning Resources

- **Nmap**: https://nmap.org/
- **Nuclei**: https://github.com/projectdiscovery/nuclei
- **CVSS**: https://www.first.org/cvss/
- **Flask**: https://flask.palletsprojects.com/
- **React**: https://react.dev/

---

## ✨ Pro Tips

1. **Scheduled Scans**: Run with cron for daily assessments
2. **Custom Templates**: Add Nuclei templates to `/nuclei-templates`
3. **Webhook Integration**: Send results to Slack/Teams
4. **Historical Tracking**: Store results in database
5. **Risk Trending**: Compare scores over time

---

**Ready to scan? Run `python app.py` and open `dashboard.html`! 🎯**
