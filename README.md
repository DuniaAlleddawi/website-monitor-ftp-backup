<div align="center">

# 🌐 Website Monitor & FTP Backup

**A Python console tool that monitors a local website, emails you when it goes down, and backs up the site as a ZIP file to an FTP server with an email confirmation.**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-XAMPP-D22128?logo=apache&logoColor=white)
![FTP](https://img.shields.io/badge/FTP-pyftpdlib-9334E6)
![Gmail](https://img.shields.io/badge/Alerts-Gmail%20SMTP-EA4335?logo=gmail&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

</div>

---

## 📖 Overview

**Website Monitor & FTP Backup** is a network-administration mini project. It combines three common server-management tasks in one script:

1. **Monitoring**: checks whether a local Apache website responds with HTTP 200.
2. **Alerting**: sends an email through Gmail when the website is down.
3. **Backup**: compresses the website folder into a timestamped ZIP file, uploads it to a local FTP server, and emails a confirmation.

Everything is recorded in a log file for later review.

## ✨ Features

- ✅ **Website health check** using the `requests` library (5-second timeout)
- 📧 **Automatic Gmail alert** when the site is down or returns a non-200 status
- 🗜️ **ZIP backups** with a timestamp in the file name (`backup_YYYY-MM-DD_HH-MM-SS.zip`)
- 📤 **FTP upload** of each backup to a local server
- 📬 **Email confirmation** after a successful backup
- 📝 **Logging** of every event to `logs/monitor.log`
- 🔐 **Safe password entry** with `getpass` (the Gmail App Password is not echoed or stored)
- 🧭 **Simple interactive menu**

## 📱 Screenshots

### Web server and website status

| Apache running (XAMPP) | Website is UP | Website is DOWN |
|:----------------------:|:-------------:|:---------------:|
| ![Apache running](apache_running.png) | ![Website up](website_up.png) | ![Website down](website_down_terminal.png) |

### FTP backup

| FTP server running | Backup uploaded to FTP storage |
|:------------------:|:------------------------------:|
| ![FTP server running](ftp_server_running.png) | ![Uploaded backups](ftp_uploaded_backup.png) |

### Email notifications

| Backup confirmation | Website-down alert |
|:-------------------:|:------------------:|
| ![Backup confirmation](gmail_backup_confirmation.png) | ![Down alert](gmail_down_alert.png) |

## 🏗️ Architecture

![Architecture](architecture.png)

| Component | Role |
|-----------|------|
| `main.py` | Main program: menu, monitoring, backup, email, and logging |
| Apache (XAMPP) | Local web server hosting `mywebsite` |
| `requests` | Sends the HTTP request to check the website |
| `shutil` | Creates the ZIP archive |
| `ftplib` + **pyftpdlib** | FTP client in the script and a local FTP test server |
| `smtplib` | Sends email through Gmail SMTP (`smtp.gmail.com:587`, STARTTLS) |
| `logging` | Writes events to `logs/monitor.log` |

## 🔄 Workflow

![Workflow](workflow.png)

### Menu options

| Option | Action |
|:------:|--------|
| **1** | Check the website status (and send an alert if it is down) |
| **2** | Create a ZIP backup, upload it to the FTP server, and send a confirmation email |
| **3** | Exit the program |

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python 3 |
| Web server | Apache (XAMPP) |
| HTTP client | `requests` |
| FTP | `ftplib` (client) and `pyftpdlib` (test server) |
| Email | `smtplib`, `email.message` (Gmail SMTP) |
| Archiving | `shutil` |
| Other | `logging`, `getpass`, `datetime`, `os` |

## 📂 Repository Structure

```
website-monitor-ftp-backup/
├── backups/                          # Generated ZIP backups
│   ├── backup_2026-07-02_13-04-29.zip
│   ├── backup_2026-07-02_13-13-37.zip
│   └── backup_2026-07-04_17-27-53.zip
├── logs/
│   ├── monitor.log                   # Application log
│   └── monitor.log.txt               # Log copy (text format)
├── main.py                           # Main application
├── requirements.txt                  # Python dependencies
├── architecture.png                  # Architecture diagram
├── workflow.png                      # Workflow diagram
├── apache_running.png                # Screenshot: Apache running
├── website_up.png                    # Screenshot: website UP
├── website_down_terminal.png         # Screenshot: website DOWN
├── ftp_server_running.png            # Screenshot: FTP server running
├── ftp_uploaded_backup.png           # Screenshot: uploaded backups
├── gmail_backup_confirmation.png     # Screenshot: backup email
├── gmail_down_alert.png              # Screenshot: down alert email
├── LICENSE
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.9 or newer
- [XAMPP](https://www.apachefriends.org/) with **Apache** running
- A website folder at `C:\xampp\htdocs\mywebsite` containing `index.html`
- A **Gmail account with an App Password** (2-Step Verification must be enabled)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/DuniaAlleddawi/website-monitor-ftp-backup.git
cd website-monitor-ftp-backup

# 2. Install dependencies
pip install -r requirements.txt
```

### Configuration

Edit the settings at the top of `main.py` if your setup is different:

```python
WEBSITE_URL    = "http://localhost/mywebsite/index.html"
WEBSITE_FOLDER = r"C:\xampp\htdocs\mywebsite"
BACKUP_FOLDER  = "backups"
FTP_HOST       = "127.0.0.1"
FTP_PORT       = 2121
```

### Gmail App Password

1. Enable **2-Step Verification** on your Google account.
2. Open **Google Account → Security → App passwords** and create a new password.
3. Use that 16-character password when the program asks for it. **Do not use your normal Gmail password.**

### Run

**1. Start Apache** from the XAMPP Control Panel.

**2. Start the local FTP server** in an Administrator terminal (create the `C:\ftp_storage` folder first):

```bash
python -m pyftpdlib --interface=127.0.0.1 --port=2121 --directory "C:\ftp_storage" --write
```

**3. Run the program** in another terminal:

```bash
python main.py
```

Enter your Gmail address and App Password, then choose an option from the menu.

## 📝 Log Example

`logs/monitor.log`:

```text
2026-07-04 22:35:53 - INFO - Website is UP. HTTP 200
2026-07-04 22:35:55 - INFO - ZIP backup created: backups\backup_2026-07-04_22-35-55.zip
2026-07-04 22:35:55 - INFO - FTP upload successful: backups\backup_2026-07-04_22-35-55.zip
2026-07-04 22:41:07 - ERROR - Website check failed: ... [WinError 10061] ... actively refused it
```

## 🧪 Testing Scenarios

| Scenario | How to test | Expected result |
|----------|-------------|-----------------|
| Website UP | Start Apache, choose option 1 | `Website Status: UP`, HTTP 200 |
| Website DOWN | Stop Apache, choose option 1 | `Website Status: DOWN` and an alert email |
| Backup success | Start Apache and the FTP server, choose option 2 | ZIP file in `backups/` and `C:\ftp_storage`, plus a confirmation email |
| FTP unavailable | Stop the FTP server, choose option 2 | ZIP is created locally and the error is logged |

## 🗺️ Roadmap

- [ ] Run checks automatically on a schedule (loop, Task Scheduler, or `schedule`)
- [ ] Send the confirmation and alert emails in separate `try` blocks so a Gmail error is not logged as an FTP error
- [ ] Add FTP username / password and FTPS support
- [ ] Support several websites and a configuration file (JSON / YAML)
- [ ] Delete old backups automatically (retention policy)
- [ ] Add response-time measurement and uptime statistics
- [ ] Support Telegram or SMS alerts
- [ ] Add unit tests

## ⚠️ Security Notes

- Never commit your Gmail address, App Password, or any credentials to GitHub.
- The test FTP server uses **anonymous write access** and is bound to `127.0.0.1` only. Do not expose it to a network.

## 🤝 Contributing

Contributions are welcome!

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

## 👩‍💻 Author

**Dunia Alleddawi**

- GitHub: [@DuniaAlleddawi](https://github.com/DuniaAlleddawi)

## 🙏 Acknowledgments

- [Requests](https://requests.readthedocs.io/) for the HTTP client
- [pyftpdlib](https://github.com/giampaolo/pyftpdlib) for the local FTP server
- [XAMPP](https://www.apachefriends.org/) for the Apache web server

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
