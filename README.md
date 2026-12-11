<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0D1117,50:0f766e,100:22d3ee&height=220&section=header&text=SecureCall&fontSize=72&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Secure%20System%20Call%20Interface&descAlignY=58&descSize=20" alt="SecureCall banner" width="100%"/>

### 🛡️ Run system commands from the browser — securely, with permissions, and with a full audit trail.

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

![Status](https://img.shields.io/badge/Status-Active-22c55e?style=flat-square)
![Course](https://img.shields.io/badge/Course-Operating%20Systems-0f766e?style=flat-square)
![Security](https://img.shields.io/badge/Focus-Security-ef4444?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

<br/>

[✨ Features](#-features) •
[⚙️ How It Works](#️-how-it-works) •
[🚀 Getting Started](#-getting-started) •
[🗂 Structure](#-project-structure) •
[🔐 Security](#-security-features) •
[🗺 Roadmap](#-roadmap)

</div>

---

## 📖 About

**SecureCall** is a web-based **Python / Flask** application that provides a **secure, controlled and auditable** way to execute system commands through a browser instead of a raw terminal.

In multi-user environments, not everyone should have the same level of system access. SecureCall solves this with **role-based access control**, **pattern-based command permissions** and **detailed activity logs** — so authorized users can get their work done without exposing the underlying system to unauthorized or malicious use.

> 🎓 Built as an **Operating Systems** course project exploring the system call interface and secure command execution.

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🔑 Authentication
Secure login and registration with hashed credentials and protected sessions.

### 👥 Role Management
- **Admin** — full access and control
- **User** — access limited by granted permissions

### 🎯 Granular Permissions
Admins define **which command patterns** each user is allowed to run.

</td>
<td width="50%" valign="top">

### 💻 Web Command Dashboard
Type a command in a simple form and get **real-time feedback** — no terminal needed.

### 📤 Output Display
`stdout` and `stderr` are shown clearly right in the interface.

### 📜 Activity Logs
Every command execution is recorded and viewable in a **history / logs** page.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 📊 Visual Insights
A responsive dashboard with **Chart.js** charts that visualise system call activity at a glance.

</td>
</tr>
</table>

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A([👤 User]) --> B[🔐 Login]
    B --> C{🎭 Role?}
    C -->|Admin| D[🛠 Full Access]
    C -->|User| E{✅ Command matches<br/>allowed pattern?}
    E -->|No| F[⛔ Blocked & Logged]
    E -->|Yes| D
    D --> G[⚡ Execute Command]
    G --> H[📝 Save to Log DB]
    H --> I[📺 Show Output + Charts]

    style A fill:#0D1117,color:#fff,stroke:#22d3ee
    style F fill:#ef4444,color:#fff,stroke:#b91c1c
    style G fill:#0f766e,color:#fff,stroke:#134e4a
    style I fill:#22d3ee,color:#0D1117,stroke:#0891b2
```

1. **Authenticate** — the user signs in and a secure session starts.
2. **Authorize** — the app checks the user's role and permitted command patterns.
3. **Execute** — approved commands run in a controlled way.
4. **Audit** — the result is logged and displayed with live feedback.

---

## 🛠 Tech Stack

| Layer | Technology |
|:---|:---|
| 🐍 Backend | Python, Flask (with blueprints) |
| 🗄 Database | SQLite |
| 🎨 Frontend | HTML, CSS, JavaScript, Bootstrap |
| 📈 Charts | Chart.js |
| 🔒 Security | CSRF protection, SQL-injection prevention, session security |

---

## 🚀 Getting Started

### Prerequisites

- 🐍 Python **3.8+**
- 📦 `pip`
- 🔧 Git

### Installation

```bash
# 1️⃣ Clone the repository
git clone https://github.com/Shubham2904kumar/SecureCall--System-Call-Interface.git
cd SecureCall--System-Call-Interface

# 2️⃣ (Recommended) Create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3️⃣ Install dependencies
pip install -r requirements.txt

# 4️⃣ Run the app
python run.py
```

Then open **http://127.0.0.1:5000** in your browser. 🎉

> 💡 If your entry file has a different name (e.g. `app.py`), use that in step 4.

---

## 🧭 Usage

1. **Register** an account (or log in with the admin account).
2. As **Admin**, open the permissions area and allow command patterns for each user.
3. As a **User**, open the **Dashboard**, enter an allowed command and press **Run**.
4. Check the **Logs** page to review the history, and the charts for activity trends.

---

## 🗂 Project Structure

```text
📦 SecureCall
 ├── 📁 app
 │    ├── 📄 __init__.py          # Initializes Flask app, database and blueprints
 │    ├── 📄 models.py            # Database models (User, SystemCallLog, ...)
 │    ├── 📁 routes
 │    │    ├── 📄 system_calls.py # System call execution, logs, chart data APIs
 │    │    └── 📄 dashboard.py    # Dashboard display logic
 │    ├── 📁 static
 │    │    ├── 📁 css             # Stylesheets
 │    │    └── 📁 js              # Scripts
 │    └── 📁 templates
 │         ├── 📄 login.html      # Login page
 │         ├── 📄 register.html   # Sign-up page
 │         └── 📄 logs.html       # Logs & history view
 ├── 📄 requirements.txt
 └── 📄 run.py                    # Application entry point
```

> 📝 *Folder names above are a guide — adjust to match your repository exactly.*

---

## 🔐 Security Features

| Protection | What it does |
|:---|:---|
| 🛡 **CSRF Protection** | Blocks forged cross-site requests on forms |
| 💉 **SQL Injection Prevention** | Uses safe, parameterised database queries |
| 🍪 **Session Security** | Protects login sessions from hijacking |
| 🔑 **Password Hashing** | Credentials are never stored in plain text |
| 🎯 **Allow-list Commands** | Users can only run command patterns an admin approved |
| 📜 **Audit Logging** | Every execution attempt is recorded |

> [!WARNING]
> Executing system commands is inherently risky. Run SecureCall only in a **controlled environment** (VM / container), keep the permitted command list **as small as possible**, and never expose it publicly without additional hardening (HTTPS, reverse proxy, rate limiting).

---

## 🗺 Roadmap

- [x] Authentication & role-based access
- [x] Pattern-based command permissions
- [x] Command execution with output display
- [x] Activity logs and charts
- [ ] Rate limiting & account lockout
- [ ] Command execution sandboxing (containers / timeouts)
- [ ] Export logs to CSV / PDF
- [ ] Email alerts for blocked or suspicious commands
- [ ] Docker support for one-command setup

---

## 🤝 Contributing

Contributions, ideas and bug reports are welcome!

1. 🍴 Fork the repository
2. 🌿 Create a branch — `git checkout -b feature/amazing-feature`
3. 💾 Commit — `git commit -m "Add amazing feature"`
4. 🚀 Push and open a **Pull Request**

---

## 👨‍💻 Author

<div align="center">

**Shubham Kumar**

[![GitHub](https://img.shields.io/badge/GitHub-Shubham2904kumar-181717?style=for-the-badge&logo=github)](https://github.com/Shubham2904kumar)

</div>

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<div align="center">

**Made with ❤️ and a lot of ☕ for the Operating Systems course**

⭐ *If you like this project, don't forget to give it a star!* ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,50:0f766e,100:0D1117&height=100&section=footer" alt="footer" width="100%"/>

</div>
