# VulnScan Pro - Vulnerability Scanning Dashboard

A professional security assessment platform that automatically scans targets using Nmap, Nuclei, and Subfinder to identify vulnerabilities, open ports, and subdomains. Features real-time risk scoring, CVSS metrics, vulnerability visualization, and PDF report export.

## 🎯 Features

✅ **Automated Vulnerability Scanning**
- Nmap for port discovery
- Nuclei for vulnerability detection
- Subfinder for subdomain enumeration

✅ **Intelligent Risk Assessment**
- Real-time risk scoring (0-10)
- Severity classification (Critical/High/Medium/Low)
- Risk level indicators with color coding

✅ **Comprehensive Dashboard**
- Open ports with service identification
- Detailed vulnerability listings with CVSS scores
- Subdomain discovery results
- Real-time scan status updates

✅ **Data Visualization**
- Severity breakdown pie charts
- Risk score progress bars
- Statistics dashboard
- Tabbed interface for different data views

✅ **Export Functionality**
- Professional PDF reports
- Scan metadata and timestamps
- Detailed vulnerability lists
- Risk summaries

## 📋 Tech Stack

### Backend
- **Flask** - Python web framework
- **Flask-CORS** - Cross-Origin Resource Sharing
- **ReportLab** - PDF generation
- **Threading** - Background scan execution

### Frontend
- **HTML5/CSS3** - Standalone version (no build tools needed)
- **React** - Component version (optional)
- **Recharts** - Data visualization (React version)
- **Chart.js** - Charting library (HTML version)

### Security Tools
- **Nmap** - Port scanning and service detection
- **Nuclei** - Vulnerability template-based scanning
- **Subfinder** - Passive subdomain discovery

## 🚀 Quick Start

### Prerequisites

```bash
# Install Python 3.8+
python --version

# Install security tools
sudo apt-get install nmap
# For Nuclei: https://github.com/projectdiscovery/nuclei
# For Subfinder: https://github.com/projectdiscovery/subfinder
```

### Installation

1. **Clone/Setup**
```bash
cd vulnscan-pro
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. **Install Dependencies**
```bash
pip install -r requirements.txt
```

3. **Run Backend**
```bash
python app.py
# Server runs on http://localhost:5000
```

4. **Access Frontend (Choose One)**

**Option A: Standalone HTML (Easiest)**
```bash
# Open dashboard.html in your browser
open dashboard.html
# Or navigate to: file:///path/to/dashboard.html
```

**Option B: React Component**
```bash
# In your React app, import and use the component
npm install recharts
# Import VulnerabilityDashboard from VulnerabilityDashboard.jsx
```

## 📖 Usage

1. **Enter Target**: Type domain (example.com) or IP address (192.168.1.1)
2. **Start Scan**: Click "Start Scan" button
3. **Monitor Progress**: Watch real-time scan status updates
4. **Review Results**:
   - **Ports Tab**: Open ports and services
   - **Vulnerabilities Tab**: Detailed vulnerability findings
   - **Subdomains Tab**: Discovered subdomains
   - **Analytics Tab**: Risk charts and statistics
5. **Export Report**: Download PDF report for documentation

## 🏗️ Project Structure

```
vulnscan-pro/
├── app.py                      # Flask backend
├── VulnerabilityDashboard.jsx  # React component
├── dashboard.html              # Standalone HTML version
├── requirements.txt            # Python dependencies
├── Dockerfile                  # Docker configuration
└── README.md                   # This file
```

## 🔧 Configuration

### Backend Settings (app.py)

```python
# Modify scanning parameters
run_nmap(target)     # Adjust nmap flags
run_nuclei(target)   # Configure nuclei severity
run_subfinder(target) # Set timeout values
```

### Risk Scoring

The dashboard calculates risk based on CVSS scores:

- **Critical** (9.0): Immediate action required
- **High** (7.5): Urgent review recommended
- **Medium** (5.0): Schedule assessment
- **Low** (2.5): Monitor and plan fixes
- **Info** (1.0): Informational only

## 📊 API Endpoints

### POST `/api/scan`
Start a new vulnerability scan
```json
Request: { "target": "example.com" }
Response: { "scan_id": "abc123", "status": "started" }
```

### GET `/api/scan/<scan_id>`
Get scan status and results
```json
Response: {
  "scan_id": "abc123",
  "target": "example.com",
  "status": "completed",
  "ports": [...],
  "vulnerabilities": [...],
  "subdomains": [...],
  "risk_assessment": { "level": "High", "score": 7.5 }
}
```

### GET `/api/report/<scan_id>`
Download PDF report
```
Returns: PDF file (scan_report_<scan_id>.pdf)
```

### GET `/api/health`
Health check endpoint

## 🐳 Docker Deployment

```bash
# Build image
docker build -t vulnscan-pro .

# Run container
docker run -p 5000:5000 -p 8080:8080 vulnscan-pro

# Access at http://localhost:8080
```

## ⚠️ Notes

### Mock Mode
If Nmap/Nuclei/Subfinder aren't installed, the dashboard returns mock data automatically for testing and development.

### CORS
Frontend and backend run on different ports. CORS is enabled for development. For production, configure properly:

```python
CORS(app, resources={r"/api/*": {"origins": ["https://yourdomain.com"]}})
```

### Performance
- Scans run in background threads
- Large port ranges may take time
- Nuclei templates require initial download

### Security Best Practices
- Use HTTPS in production
- Validate and sanitize all inputs
- Implement authentication for production
- Rate limit scan requests
- Store reports securely

## 📝 Sample Report

PDF reports include:
- Scan metadata (target, date, ID)
- Risk assessment summary
- Open ports listing
- Vulnerability details with CVSS scores
- Remediation recommendations

## 🔐 Production Hardening

1. **Authentication**
```python
from flask_httpauth import HTTPBasicAuth
auth = HTTPBasicAuth()
```

2. **Rate Limiting**
```python
from flask_limiter import Limiter
limiter = Limiter(app)
```

3. **Input Validation**
```python
from ipaddress import ip_address
def validate_target(target):
    try:
        ip_address(target)
    except:
        # Validate as domain
```

4. **HTTPS**
```python
app.config['SESSION_COOKIE_SECURE'] = True
app.config['SESSION_COOKIE_HTTPONLY'] = True
```

## 🐛 Troubleshooting

**Port already in use**
```bash
# Use different port
python app.py --port 5001
```

**Nmap not found**
```bash
# Install nmap
sudo apt-get install nmap
```

**CORS errors**
```bash
# Check backend is running
curl http://localhost:5000/api/health
```

**Slow scans**
```bash
# Reduce port range in app.py
# Modify '--top-ports' parameter
```

## 📚 Additional Resources

- [Nmap Documentation](https://nmap.org/docs/)
- [Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates)
- [Subfinder Guide](https://github.com/projectdiscovery/subfinder)
- [CVSS Calculator](https://www.first.org/cvss/calculator/3.1)

## 📄 License

MIT License - Feel free to use and modify

## 🤝 Contributing

Contributions welcome! Areas for enhancement:
- Additional scanning tools (Burp, ZAP)
- Machine learning-based risk prediction
- Automated remediation suggestions
- Compliance reporting (PCI-DSS, OWASP)
- Team collaboration features

## 💡 Future Enhancements

🔄 **Scheduled Scans** - Automated recurring assessments
📧 **Email Reports** - Automatic report distribution
🔗 **API Integration** - Connect with issue trackers
📈 **Historical Trends** - Track vulnerability metrics over time
🌐 **Multi-target** - Scan multiple targets simultaneously
🎯 **Custom Rules** - Create custom scanning templates

## 📞 Support

For issues, questions, or feature requests:
1. Check troubleshooting section above
2. Review API endpoints documentation
3. Verify tool installations
4. Check Flask error logs

---

**VulnScan Pro** - Professional Security Assessment Made Simple
