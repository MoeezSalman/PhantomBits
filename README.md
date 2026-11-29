# PhantomBits – Secure Image Steganography & Steganalysis

## 1. Project Overview

PhantomBits is a secure image steganography application that combines cryptography and steganalysis to protect confidential communication.

It uses AES-256-GCM encryption, Scrypt key derivation, RSA-2048 encryption, and Least Significant Bit (LSB) steganography to encrypt and hide messages inside PNG images.

## 2. Prerequisites

Before starting, make sure the following tools are installed:

- Python 3.10 or above
- Git
- pip (Python package manager)
- Visual Studio Code (recommended)
- MongoDB Atlas account
- Gmail account with an App Password

## 3. Clone the GitHub Repository

Open PowerShell or the VS Code terminal.

Navigate to the directory where you want to store the project:

```bash
cd Desktop
```

Clone the repository:

```bash
git clone https://github.com/MoeezSalman/PhantomBits.git
```

Navigate into the project directory:

```bash
cd PhantomBits
```

## 4. Create a Virtual Environment

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows PowerShell:**

```powershell
venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```cmd
venv\Scripts\activate
```

## 5. Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

## 6. Configure Application Credentials

PhantomBits requires MongoDB Atlas connectivity and Gmail SMTP credentials.

### Gmail Configuration

Create a folder named `.streamlit` in the project directory.

Inside it, create a file named `secrets.toml`.

Add the Gmail credentials using the configuration keys expected by the application:

```toml
GMAIL_USER = "your_email@gmail.com"
GMAIL_APP_PASSWORD = "your_gmail_app_password"
uri = "MongoDB_Connection_String"
```

Replace the example values with your actual Gmail credentials.

### MongoDB Configuration

Configure the MongoDB Atlas connection URI required by the authentication module.

Make sure:
- Your MongoDB Atlas cluster is running.
- Your database user has the required permissions.
- Your network access settings allow the application to connect.
- Your database credentials are kept private.

Do not upload actual credentials or secret configuration files to GitHub.

## 7. Run PhantomBits

After installing the dependencies and configuring the required credentials, execute:

```bash
python -m streamlit run app.py
```

The Streamlit server will start and display a local URL.

Open the following address in your browser:

```text
http://localhost:8501
```

The PhantomBits application will now be accessible locally.

## 8. Application Features

After launching the application, users can access:

1. Dashboard – Overview of the application.
2. Encode Message – Encrypt and hide confidential messages inside PNG images.
3. Decode Message – Extract and decrypt hidden messages.
4. Manage Keys – Manage RSA public and private keys.
5. Image Analysis – Examine images using header detection and RS analysis.
6. Performance Evaluation – Evaluate image quality using PSNR, MSE, and SSIM.

## 9. Stop the Application

To stop the Streamlit server, press:

```text
Ctrl + C
```

## 10. Troubleshooting

**Git is not recognized:**

Install Git and restart your terminal.

**Dependencies installation fails:**

Make sure your virtual environment is activated and run:

```bash
python -m pip install -r requirements.txt
```

**MongoDB connection error:**

Check your MongoDB URI, database credentials and network access settings.

**Gmail authentication error:**

Verify your Gmail address and App Password.

**Streamlit command error:**

Run the application using:

```bash
python -m streamlit run app.py
```

