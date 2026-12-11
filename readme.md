# YF OSINT Platform

![YF OSINT Platform](https://img.shields.io/badge/YF%20OSINT-Platform-blue)
![Version](https://img.shields.io/badge/version-1.0.0-green)
![License](https://img.shields.io/badge/license-MIT-yellow)
![Python](https://img.shields.io/badge/python-3.11+-blue)
![React](https://img.shields.io/badge/react-18+-blue)

**Copyright © Yazılım Forum İstihbarat Ekibi**  
**Licensed under MIT License**

## 🚀 Overview

YF OSINT Platform is a comprehensive, web-based cybersecurity intelligence and OSINT (Open Source Intelligence) platform designed for authorized security testing, research, and intelligence gathering operations. The platform has been completely redesigned to eliminate Docker dependencies and provide a native, optimized experience across all operating systems.

### ✨ Key Features

- **🌐 Web-Based Interface**: Modern React frontend with Material-UI components
- **🔧 300+ Modules**: Extensive collection of OSINT, network, security, and system modules
- **🤖 AI-Powered Analysis**: Intelligent threat detection and automated report generation
- **🔒 Enterprise Security**: 2FA, encryption, audit logging, and role-based access control
- **📊 Real-Time Monitoring**: Live system metrics, task progress, and log streaming
- **📈 Advanced Reporting**: PDF, HTML, JSON, and CSV report generation
- **🔄 Automation**: Scheduled tasks, webhooks, and workflow automation
- **🐳 Containerized**: Full Docker support with docker-compose
- **🌍 Multi-Platform**: Windows, Linux, macOS, Android, iOS compatible
- **🔍 Auto OS Detection**: Automatic operating system detection with platform-specific setup guides
- **🛠️ Smart Installation**: Intelligent prerequisite checking and troubleshooting
- **🚀 Advanced Web Server**: Python FastAPI + PHP-FPM integration for dynamic content serving
- **📁 Static File Service**: Optimized serving of HTML, CSS, JS, and media files
- **🔗 RESTful API**: Comprehensive API endpoints for system management and integration
- **🛡️ Cyber Security Panel**: Hacking-themed management interface with real-time monitoring
- **🤖 Intelligent Analysis Engine**: Hidden AI components for advanced threat detection
- **🔐 Advanced Security**: Multi-layer authentication, rate limiting, and security logging
- **📊 Real-time Monitoring**: Live system metrics, threat detection, and security events
- **🗄️ JSON Database**: PostgreSQL/MongoDB bağımsız, JSON tabanlı veri yönetimi
- **📝 Advanced Log Management**: Otomatik log temizleme ve arşivleme sistemi
- **🔍 Enhanced OSINT Tools**: Sosyal medya, e-posta ve domain analiz araçları
- **🖥️ System Management**: Dosya yöneticisi ve sistem kaynak izleme

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Web Frontend (React)                     │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │   Dashboard │ │   Modules   │ │   Reports   │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ REST API / WebSocket
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 Backend API (FastAPI)                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │  Auth API   │ │  Module API │ │  System API │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                Core Modules Engine                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │   OSINT     │ │   Network    │ │   Security  │          │
│  │  Modules    │ │   Modules    │ │   Modules   │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Database Layer                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐          │
│  │ PostgreSQL  │ │   Redis     │ │   MongoDB   │          │
│  │ (Main Data) │ │  (Cache)    │ │ (Logs/AI)  │          │
│  └─────────────┘ └─────────────┘ └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
```

## 🛠️ Technology Stack

### Backend
- **FastAPI** - High-performance API framework
- **Python 3.11+** - Core language
- **SQLAlchemy** - ORM
- **PostgreSQL** - Primary database
- **Redis** - Caching & sessions
- **MongoDB** - Logs & AI data
- **Celery** - Background tasks

### Frontend
- **React 18** - Modern UI framework
- **TypeScript** - Type safety
- **Material-UI** - Component library
- **Redux Toolkit** - State management
- **Chart.js** - Data visualization

### Infrastructure
- **Docker** - Containerization
- **Nginx** - Reverse proxy
- **GitHub Actions** - CI/CD

## 📦 Installation

### 🔍 Automatic OS Detection & Setup

YF OSINT Platform includes an intelligent operating system detection system that automatically identifies your platform and provides customized installation instructions.

**Features:**
- **🔍 OS Detection**: Automatically detects Windows, macOS, and Linux distributions
- **📋 Prerequisite Checking**: Verifies Docker, Git, and system requirements
- **🛠️ Platform-Specific Guides**: Tailored installation instructions for each OS
- **🚀 Quick Start Commands**: Ready-to-use commands for your platform
- **🔧 Troubleshooting**: Automatic diagnosis of common installation issues

**Usage:**
```bash
# Run the OS detection and setup guide
python os_detector.py

# Or integrate with main application
python main.py
# Select option [3] for System Information and Setup Guide
```

### Prerequisites

- Docker and Docker Compose
- Git
- 8GB+ RAM recommended
- 20GB+ disk space

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/yazilimforum/yf-osint-platform.git
   cd yf-osint-platform
   ```

2. **Hızlı Kurulum (Önerilen)**
   ```bash
   python quick_setup.py
   # Otomatik kurulum ve başlatma
   ```

3. **Manuel Kurulum**
   ```bash
   python installer.py
   # Detaylı kurulum seçenekleri
   ```

4. **Sistem Başlatma**
   ```bash
   # Windows
   start_yf_osint.bat
   
   # Linux/macOS
   ./start_yf_osint.sh
   ```

5. **Access the platform**
   - Cyber Panel: http://localhost:8080
   - Web Server: http://localhost:8000
   - Admin Panel: admin_panel/index.html
   - Default Admin: `admin` / `admin123`

### 🗄️ JSON Database System

YF OSINT Platform artık tamamen JSON tabanlı veri yönetimi kullanır:

- **PostgreSQL/MongoDB Bağımsız**: Artık veritabanı kurulumu gerekmez
- **Otomatik Backup**: Tüm veri değişiklikleri otomatik yedeklenir
- **CRUD Operations**: Tam CRUD desteği JSON dosyaları üzerinde
- **Performance Optimization**: In-memory caching ve optimizasyonlar
- **Data Integrity**: Dosya kilitleri ve senkronizasyon

### 📝 Advanced Log Management

Gelişmiş log yönetim sistemi:

- **Otomatik Temizleme**: Yaş ve boyut bazlı log temizleme
- **Arşivleme**: Eski logların otomatik sıkıştırılması
- **Web Panel Entegrasyonu**: Log yönetimi web arayüzünden
- **Arama ve Filtreleme**: Gelişmiş log arama özellikleri
- **Export**: Log verilerini dışa aktarma

### 🔍 Enhanced OSINT Tools

Yeni OSINT araçları:

- **Sosyal Medya OSINT**: Twitter, Instagram, Facebook, LinkedIn analizi
- **E-posta OSINT**: E-posta doğrulama ve veri sızıntısı kontrolü
- **Domain OSINT**: WHOIS, DNS, SSL ve güvenlik analizi
- **Toplu Analiz**: Çoklu hedef analizi
- **Risk Değerlendirmesi**: Otomatik risk skorlama

### 🖥️ System Management

Sistem yönetim araçları:

- **Dosya Yöneticisi**: Web tabanlı dosya işlemleri
- **Sistem İzleme**: CPU, RAM, Disk kullanımı
- **Process Yönetimi**: Çalışan süreçlerin izlenmesi
- **Ağ İzleme**: Ağ bağlantıları ve trafiği
- **Komut Çalıştırma**: Güvenli sistem komutları

### 🚀 Advanced Web Server

YF OSINT Platform includes a powerful web server system that combines Python FastAPI with PHP-FPM for dynamic content serving:

```bash
# Start the advanced web server
cd web_server
python main.py

# Access the web server
# Main Page: http://localhost:8000
# API Docs: http://localhost:8000/docs
# PHP Demo: http://localhost:8000/php/hello.php
```

**Web Server Features:**
- **FastAPI Backend**: High-performance Python web framework
- **PHP-FPM Integration**: Dynamic PHP content processing
- **Static File Service**: Optimized serving of HTML, CSS, JS files
- **RESTful API**: Comprehensive API endpoints
- **Health Monitoring**: System health checks and metrics
- **Security**: Built-in security features and error handling

### Manual Installation

<details>
<summary>Click to expand manual installation steps</summary>

1. **Backend Setup**
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   uvicorn app.main:app --reload
   ```

2. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm start
   ```

3. **Database Setup**
   ```bash
   # PostgreSQL
   createdb yf_osint
   psql yf_osint < database/init.sql
   
   # Redis
   redis-server
   
   # MongoDB
   mongod
   ```

</details>

## 🎯 Module Categories

### 🔍 OSINT Modules (50+)
- **Social Media Intelligence**: Twitter, Instagram, GitHub, LinkedIn, etc.
- **Email Intelligence**: Email validation, breach checking, domain analysis
- **Phone Intelligence**: Number lookup, carrier identification
- **Domain Intelligence**: DNS resolution, WHOIS, subdomain enumeration
- **Image Intelligence**: Reverse image search, EXIF analysis, OCR
- **Document Intelligence**: PDF analysis, metadata extraction
- **Dark Web Intelligence**: Tor network scanning, hidden services

### 🌐 Network Modules (50+)
- **Port Scanning**: TCP/UDP port scanning, service detection
- **Vulnerability Assessment**: CVE scanning, security misconfigurations
- **Network Mapping**: Network topology discovery, device identification
- **Traffic Analysis**: Packet capture, protocol analysis
- **Wireless Security**: WiFi scanning, WPS testing
- **Protocol Analysis**: HTTP, FTP, SMTP, SNMP analysis

### 🛡️ Security Modules (50+)
- **Threat Detection**: Malware analysis, IOC scanning
- **Password Analysis**: Hash cracking, password strength testing
- **Encryption Tools**: AES, RSA, ChaCha20 encryption/decryption
- **Security Assessment**: Penetration testing, compliance checking
- **Incident Response**: Forensic analysis, evidence collection
- **Risk Assessment**: Threat modeling, vulnerability scoring

### ⚙️ System Modules (50+)
- **Process Monitoring**: System process analysis, malware detection
- **File Analysis**: File integrity checking, malware scanning
- **Registry Analysis**: Windows registry analysis
- **Memory Analysis**: RAM dump analysis, malware detection
- **Log Analysis**: System log parsing, anomaly detection
- **Performance Monitoring**: System resource monitoring

### 🤖 Automation Modules (50+)
- **Task Scheduling**: Cron-like task scheduling
- **Workflow Automation**: Multi-step operation automation
- **Alert Management**: Real-time alerting and notifications
- **Report Generation**: Automated report creation and distribution
- **Data Processing**: Batch data processing and analysis
- **Integration Tools**: API integrations, webhook support

## 🔧 Configuration

### Environment Variables

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/yf_osint
REDIS_URL=redis://localhost:6379
MONGODB_URL=mongodb://localhost:27017/yf_logs

# Security
SECRET_KEY=your-secret-key-here
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# External APIs
SHODAN_API_KEY=your-shodan-key
CENSYS_API_ID=your-censys-id
CENSYS_API_SECRET=your-censys-secret
OPENAI_API_KEY=your-openai-key

# Features
AI_ENABLED=true
MAX_CONCURRENT_TASKS=10
TASK_TIMEOUT=300
```

### Module Configuration

Modules can be configured through the web interface or configuration files:

```yaml
# modules/config.yml
modules:
  dns_resolver:
    enabled: true
    timeout: 30
    max_retries: 3
  
  port_scanner:
    enabled: true
    max_workers: 100
    default_timeout: 1
```

## 📊 Usage Examples

### Web Interface

1. **Login** to the platform
2. **Navigate** to Modules section
3. **Select** a module (e.g., DNS Resolver)
4. **Configure** parameters
5. **Execute** the module
6. **View** results in real-time
7. **Generate** reports

### API Usage

```python
import requests

# Login
response = requests.post('http://localhost:8000/api/v1/auth/login', {
    'username': 'admin',
    'password': 'admin123'
})
token = response.json()['access_token']

# Run DNS Resolver
headers = {'Authorization': f'Bearer {token}'}
response = requests.post('http://localhost:8000/api/v1/modules/run', {
    'module_name': 'dns_resolver',
    'parameters': {'domain': 'example.com'},
    'target': 'example.com'
}, headers=headers)

task_id = response.json()['task_id']

# Check status
response = requests.get(f'http://localhost:8000/api/v1/tasks/{task_id}', headers=headers)
print(response.json())
```

### CLI Usage

```bash
# Using the CLI tool
yf-osint --module dns_resolver --target example.com
yf-osint --module port_scanner --target 192.168.1.1 --ports 1-1000
yf-osint --module social_media_search --username john_doe
```

## 🔒 Security Features

### Authentication & Authorization
- **JWT Tokens**: Secure token-based authentication
- **2FA Support**: Two-factor authentication with TOTP
- **Role-Based Access**: Admin, analyst, operator roles
- **API Key Management**: Secure API key generation and management
- **Session Management**: Secure session handling

### Data Protection
- **End-to-End Encryption**: AES-256 encryption for sensitive data
- **Secure Storage**: Encrypted file storage
- **Data Anonymization**: Automatic PII removal
- **Audit Logging**: Comprehensive activity logging
- **GDPR Compliance**: Data protection and privacy controls

### Network Security
- **HTTPS Enforcement**: SSL/TLS encryption
- **CORS Configuration**: Cross-origin request security
- **Rate Limiting**: DDoS protection
- **Firewall Rules**: Network access control
- **Security Headers**: Comprehensive security headers

## 📈 Monitoring & Analytics

### System Metrics
- **CPU Usage**: Real-time CPU monitoring
- **Memory Usage**: RAM utilization tracking
- **Disk Usage**: Storage space monitoring
- **Network I/O**: Network traffic analysis
- **Active Connections**: Connection monitoring

### Performance Analytics
- **Task Performance**: Execution time analysis
- **Module Usage**: Popular module tracking
- **User Activity**: User behavior analytics
- **Error Rates**: System error monitoring
- **Throughput**: Request/response metrics

### Logging
- **Application Logs**: Detailed application logging
- **Security Logs**: Security event logging
- **Audit Logs**: User action tracking
- **Error Logs**: Error and exception logging
- **Performance Logs**: Performance metrics logging

## 🤖 AI Integration

### Threat Detection
- **Anomaly Detection**: AI-powered anomaly identification
- **Threat Scoring**: Intelligent threat assessment
- **Pattern Recognition**: Behavioral pattern analysis
- **Risk Assessment**: Automated risk evaluation

### Report Generation
- **Automated Reports**: AI-generated intelligence reports
- **Natural Language**: Human-readable report generation
- **Insight Extraction**: Key finding identification
- **Trend Analysis**: Historical trend analysis

### Data Analysis
- **Sentiment Analysis**: Social media sentiment analysis
- **Entity Extraction**: Named entity recognition
- **Classification**: Data categorization
- **Clustering**: Data grouping and analysis

## 🔄 Automation

### Task Scheduling
- **Cron-like Scheduling**: Flexible task scheduling
- **Recurring Tasks**: Automated recurring operations
- **Conditional Execution**: Rule-based task execution
- **Dependency Management**: Task dependency handling

### Workflow Automation
- **Multi-step Operations**: Complex workflow automation
- **Conditional Logic**: If-then-else automation
- **Data Pipelines**: Automated data processing
- **Integration Workflows**: Cross-system automation

### Alerting
- **Real-time Alerts**: Immediate notification system
- **Multi-channel**: Email, SMS, webhook notifications
- **Escalation**: Automatic alert escalation
- **Custom Rules**: User-defined alert conditions

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/refresh` - Token refresh
- `POST /api/v1/auth/logout` - User logout

### Module Endpoints
- `GET /api/v1/modules/` - List available modules
- `GET /api/v1/modules/{module_name}` - Get module info
- `POST /api/v1/modules/run` - Execute module
- `GET /api/v1/modules/run/{task_id}/status` - Check task status

### Task Endpoints
- `GET /api/v1/tasks/` - List user tasks
- `GET /api/v1/tasks/{task_id}` - Get task details
- `POST /api/v1/tasks/{task_id}/cancel` - Cancel task
- `DELETE /api/v1/tasks/{task_id}` - Delete task

### Report Endpoints
- `GET /api/v1/reports/` - List reports
- `POST /api/v1/reports/` - Create report
- `GET /api/v1/reports/{report_id}` - Get report details
- `GET /api/v1/reports/{report_id}/download` - Download report

### System Endpoints
- `GET /api/v1/system/health` - Health check
- `GET /api/v1/system/metrics` - System metrics
- `GET /api/v1/system/info` - System information
- `GET /api/v1/system/logs` - System logs

## 🧪 Testing

### Unit Tests
```bash
cd backend
pytest tests/ -v
```

### Integration Tests
```bash
cd backend
pytest tests/integration/ -v
```

### Frontend Tests
```bash
cd frontend
npm test
```

### End-to-End Tests
```bash
npm run test:e2e
```

## 🚀 Deployment

### Native Deployment
```bash
# Production deployment
python start_system.py
# Select option 1 for Cyber Panel
```

### Kubernetes Deployment
```bash
# Apply Kubernetes manifests
kubectl apply -f k8s/
```

### Cloud Deployment
- **AWS**: ECS, EKS, Lambda support
- **Azure**: Container Instances, AKS support
- **GCP**: Cloud Run, GKE support
- **DigitalOcean**: Droplet, App Platform support

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Setup
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

### Code Style
- **Python**: Black, isort, flake8
- **TypeScript**: ESLint, Prettier
- **Documentation**: Sphinx, JSDoc

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

This software is intended for educational and authorized security testing purposes only. Users are responsible for ensuring compliance with applicable laws and regulations. The authors and contributors are not responsible for any misuse or damage caused by this software.

## 📞 Support

- **Documentation**: [docs.yfosint.com](https://docs.yfosint.com)
- **Issues**: [GitHub Issues](https://github.com/yazilimforum/yf-osint-platform/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yazilimforum/yf-osint-platform/discussions)
- **Email**: support@yfosint.com

## 🙏 Acknowledgments

- **Yazılım Forum İstihbarat Ekibi** - Development team
- **Open Source Community** - Libraries and tools
- **Security Researchers** - Vulnerability research
- **Contributors** - Code contributions and feedback

---

**Made with ❤️ by Yazılım Forum İstihbarat Ekibi**