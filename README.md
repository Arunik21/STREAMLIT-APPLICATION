# STREAMLIT-APPLICATION
A full-stack Streamlit application that automates Permanent Employment Certificate generation using employee records, QR codes, and secure certificate logging.
# 🏥 Medical Permanent Employment Certificate Management System

A professional **Streamlit-based web application** developed to automate the generation and management of Permanent Employment Certificates for medical employees. The application provides an intuitive web interface for HR personnel to verify employee eligibility, generate authenticated certificates, create QR codes, and maintain digital records efficiently.

---

# 🌐 Overview

Managing employee certificates manually is time-consuming and prone to human error. This application digitizes the entire certificate generation workflow by allowing authorized users to search employee records, verify eligibility based on predefined criteria, generate professionally formatted certificates, and securely maintain certificate logs.

Built using **Python** and **Streamlit**, the application transforms a traditional notebook-based workflow into an interactive web application that can be used through any modern web browser.

---

# ✨ Key Features

### 👤 Employee Management
- Search employees using Employee Name or eHRMS Code
- Display employee details instantly
- Validate employee information before certificate generation

### ✅ Eligibility Verification
- Automatically checks minimum service tenure
- Verifies employee working status
- Prevents certificate generation for ineligible employees
- Displays meaningful validation messages

### 📄 Certificate Generation
- Generates professional Permanent Employment Certificates
- Automatically fills employee information
- Uses a predefined certificate template
- Creates unique certificate numbers

### 🔐 QR Code Authentication
- Generates a unique QR Code for every certificate
- Stores employee and certificate information inside the QR Code
- Enables quick verification of certificate authenticity

### 📋 Certificate Logging
- Automatically records every generated certificate
- Maintains generation date and time
- Prevents duplicate certificate records
- Stores logs in Excel for easy tracking

### 📥 Download Support
- Save certificates as PNG images
- Download generated certificates directly from the web application
- Maintain organized certificate records

### 🌐 Interactive Web Interface
- Simple and clean Streamlit dashboard
- Responsive layout
- Easy navigation
- Real-time processing
- User-friendly design

---

# ⚙️ How the Application Works

```text
Employee Search
        │
        ▼
Load Employee Database
        │
        ▼
Eligibility Verification
        │
        ▼
Generate Certificate Number
        │
        ▼
Generate QR Code
        │
        ▼
Create Certificate
        │
        ▼
Update Certificate Log
        │
        ▼
Download Certificate
```

The complete workflow is performed within a few seconds through a simple web interface.

---

# 🏗️ Project Architecture

```text
User
 │
 ▼
Streamlit Interface (app.py)
 │
 ├───────────────┐
 ▼               ▼
Employee      Eligibility
Database       Validation
 │               │
 └──────┬────────┘
        ▼
Certificate Generator
        │
        ▼
QR Code Generator
        │
        ▼
Certificate Logger
        │
        ▼
Generated Certificate
```

---

# 📂 Project Structure

```text
medical-permanent-employment-certificate-system/

│
├── app.py
│
├── config/
│     └── settings.py
│
├── data/
│     └── employee_database.xlsx
│
├── templates/
│     └── certificate_template_final.png
│
├── utils/
│     ├── data_loader.py
│     ├── eligibility.py
│     ├── certificate_generator.py
│     ├── qr_generator.py
│     ├── logger.py
│     ├── helper.py
│     └── certificate_number.py
│
├── output/
│     ├── certificates/
│     ├── qr_codes/
│     └── logs/
│
├── assets/
│
├── requirements.txt
│
└── README.md
```

---

# 🛠️ Technologies Used

- Python 3.11
- Streamlit
- Pandas
- Pillow (PIL)
- OpenPyXL
- QRCode
- VS Code
- Git
- GitHub

---

# 🚀 Running the Project

Clone the repository

```bash
git clone https://github.com/yourusername/medical-permanent-employment-certificate-system.git
```

Navigate to the project

```bash
cd medical-permanent-employment-certificate-system
```

Install dependencies

```bash
pip install -r requirements.txt
```

Start the Streamlit application

```bash
streamlit run app.py
```

The application will automatically open in your browser.

---

# 📌 Future Enhancements

- Admin Login System
- HR User Authentication
- SQLite / MySQL Database
- PDF Certificate Generation
- Digital Signature Integration
- Email Certificate Delivery
- Online Certificate Verification
- Dashboard Analytics
- Employee Management Panel
- Certificate Search Portal

---

# 🎓 Learning Journey

This project represents my transition from a notebook-based prototype to a modular web application.

During its development, I learned about:

- Building interactive web applications using Streamlit
- Organizing Python projects into reusable modules
- Software engineering practices
- QR Code integration
- Image processing
- Working with Excel datasets
- Application architecture
- Git & GitHub workflow



---

⭐ If you found this project interesting, feel free to star the repository and share your feedback.
