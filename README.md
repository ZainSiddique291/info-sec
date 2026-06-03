# Shield Crypt: Multi-Mode File Encryption & Decryption Tool
An Advanced Information Security Project demonstrating AES-256-GCM, PBKDF2HMAC, and MongoDB Localhost logs tracking.

---

## 🌟 Project Overview

**Shield Crypt** is a highly secure, modern, and production-grade Desktop File Encryption and Decryption Tool. It protects sensitive user documents, media, and files using the industry-standard **AES-256-GCM** (Galois/Counter Mode) authenticated symmetric encryption algorithm.

The application supports:
- **Password-Based Encryption**: Derives secure 256-bit keys using standard key derivation (PBKDF2HMAC with SHA-256, random salts, and 100,000 iterations).
- **Keyfile-Based Encryption**: Directly generates high-entropy raw symmetric keys using a Cryptographically Secure Pseudo-Random Number Generator (CSPRNG).
- **MongoDB Log Database**: A local MongoDB database storing operation logs (filenames, timestamps, protocols, success status) and salted master password hashes to lock/unlock the console.
- **Modern Dark Theme GUI**: Built with CustomTkinter for a premium and interactive layout, including dynamic password strength indicators and detailed security dashboards.

---

## 🛡️ Security Architecture & Methodology

### 1. Symmetric Encryption: AES-256-GCM
Instead of using basic legacy encryption modes (like AES-CBC or Fernet/AES-128-CBC) which require manual MAC construction to verify integrity, Shield Crypt uses **AES-256-GCM**.
- **AEAD (Authenticated Encryption with Associated Data)**: GCM provides both confidentiality and data integrity.
- **Authentication Tag (16 bytes)**: Every encrypted file produces a tag. During decryption, if the file has been tampered with or modified by even one bit, the GCM engine throws an error, preventing **Chosen-Ciphertext Attacks (CCA)**.
- **Initialization Vector (IV) (12 bytes)**: A unique, cryptographically random nonce generated for every single file encryption to ensure that encrypting the same file twice yields entirely different ciphertexts.

### 2. Key Derivation: PBKDF2HMAC
Passwords entered by humans do not have enough entropy to be used directly as AES keys. Shield Crypt implements **PBKDF2 (Password-Based Key Derivation Function 2)**:
- **Hash Function**: SHA-256
- **Salt (16 bytes)**: Random bytes concatenated with the password to defend against Rainbow Table dictionary attacks.
- **Iterations (100,000)**: Computational stretching slows down brute-force attacks significantly.

### 3. Session Authentication & Timing Attack Defense
- The console is locked by a Master Password.
- Its hash is stored in MongoDB using PBKDF2HMAC (120,000 iterations).
- Password verification utilizes constant-time comparison (`secrets.compare_digest`) to prevent timing side-channel attacks.

### 4. Database Schema (MongoDB Localhost)
Shield Crypt connects to `mongodb://localhost:27017` and creates `file_security_db`:
- **`auth` Collection**:
  - `type`: "master_password"
  - `password_hash`: Salted hash of master password (hex)
  - `salt`: Hash salt (hex)
  - `created_at`: Registration timestamp
- **`logs` Collection**:
  - `filename`: Base name of the file
  - `filepath`: Absolute file path
  - `operation`: "Encrypt" / "Decrypt" / "KeyGen"
  - `status`: "Success" / "Failed"
  - `details`: Protocol used (e.g. "AES-256-GCM / Password protected")
  - `timestamp`: Date and time of operation

---

## 📁 File Structure

```text
d:/info-sec project/
├── main.py              # Application Entry Point
├── crypto_engine.py     # AES-256-GCM & PBKDF2HMAC Primitives
├── database.py          # MongoDB Database Client & CRUD Operations
├── auth.py              # Master Password hashing and comparison
├── gui.py               # Modern UI layout, screens, dashboards, and event hooks
├── requirements.txt     # Python Dependencies
├── test_crypto.py       # Automated cryptographical/database testing script
└── README.md            # This Project Manual & Guide
```

---

## 🚀 Getting Started

### Step 1: Install MongoDB
Ensure MongoDB is running locally on your system:
- **Download**: [MongoDB Community Server](https://www.mongodb.com/try/download/community)
- **Port**: Default port `27017` (The app connects to `mongodb://localhost:27017` automatically).

### Step 2: Install Python Dependencies
Install the required security and GUI libraries using `pip`:
```bash
pip install -r requirements.txt
```

### Step 3: Run Automated Tests (Verification)
Verify that the cryptographic module and MongoDB connection are operating flawlessly:
```bash
python test_crypto.py
```

### Step 4: Run the Desktop GUI Application
Start the main application dashboard:
```bash
python main.py
```

*Note: If MongoDB is offline, the app displays a red status banner and falls back to offline mode so you can still demonstrate encryption/decryption using passwords or keyfiles!*

---

## 🎤 Presentation Flow (2 Students)

For university evaluations, split the presentation as follows:

### 👤 Student 1: Slides & Theoretical Concepts
1. **Introduction**: Problem Statement (confidentiality, integrity, unauthorized file access).
2. **Project Objectives**: Securing file storages, preventing tampering, and recording a tamper-proof log history.
3. **Cryptographic Foundations**:
   - AES-256-GCM (What is GCM? Why is it better than CBC? What is AEAD?).
   - Key Derivation Functions: How PBKDF2HMAC protects weak user passwords.
4. **Architecture Design**: Detail the data flow from Plaintext + Password/Key to Ciphertext and Database schema logs.

### 👤 Student 2: Implementation & Live Demo
1. **Source Code Walkthrough**:
   - Show [crypto_engine.py](file:///d:/info-sec%20project/crypto_engine.py) to explain GCM tag appending.
   - Show [database.py](file:///d:/info-sec%20project/database.py) to showcase MongoDB localhost CRUD queries.
2. **Live Demonstration**:
   - **First Run**: Setup the Master Password.
   - **Password-Based Encryption**: Encrypt a text file or PDF, attempt to open the `.enc` file (show it is unreadable), and then decrypt it using the password.
   - **Tamper Demonstration**: Edit a single character inside the `.enc` file (corrupting it) and attempt decryption. Show the error handled by GCM integrity verification!
   - **Keyfile Generation**: Generate a `.key` file and encrypt a file using it.
   - **Database Logging**: Navigate to the History Log tab to view real-time MongoDB logs.
