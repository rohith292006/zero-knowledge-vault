---

# 🛡️ Zero-Knowledge Vault

The **Zero-Knowledge Vault** is a decentralized, client-side web application developed using HTML, CSS, and JavaScript that provides a high-security environment for text encryption and decryption. Built using the browser's native Web Crypto API (AES-GCM 256-bit), the application functions as an ephemeral cryptographic locker that ensures complete user privacy without relying on external servers or cloud databases.

The interface is engineered with a split-panel design for simultaneous encryption/decryption operations, paired with an administrative security command center that prevents physical and digital data extraction.

---

### 🎯 Objectives of the Project

* To implement enterprise-grade symmetric encryption completely on the client side.
* To manage volatile memory states using hybrid web storage strategies.
* To demonstrate advanced asynchronous JavaScript, binary-to-hex buffer conversions, and native Web APIs.
* To create a secure cryptographic lifecycle featuring local key destruction (shredding).
* To design an offline, serverless architecture that allows complete local data portability.

---

### 🧩 Key Features

* **Advanced AES-GCM 256-Bit Encryption:** Uses industry-standard symmetric cryptography with unique, dynamically generated 96-bit Initialization Vectors (IV) for every encryption operation.
* **PBKDF2 Key Derivation:** Processes user-defined master keys through a 100,000-iteration hashing matrix (SHA-256) to ensure high-entropy cryptographic keys.
* **Hybrid Storage & Stealth Mode:** Form text fields automatically zero-out and blank when the browser tab is exited (using `sessionStorage`), while encrypted fragments sit securely in the background (`localStorage`).
* **Dynamic Salt-Shredding:** An administrative override command permanently destroys the background system salt, making old ciphers mathematically impossible to decrypt.
* **Local Data Portability:** Allows operators to download a flat, secure `.json` snapshot of their configuration to securely migrate their vault to a different PC.
* **Device-Isolated Admin Authentication:** Leverages secure, non-invertible SHA-256 local hashing for administrative tasks instead of exposing plaintext passwords in the source code.

---

### 🛠️ Technologies Used

| Technology | Description |
| --- | --- |
| **HTML5** | Content semantic layout, password inputs, and dynamic action panel structures. |
| **CSS3** | Cyberpunk-inspired dark mode layout, responsive grid panels, and interactive feedback boxes. |
| **JavaScript (ES6+)** | Handles asynchronous event loops, binary buffer array manipulation, and JSON stream compilation. |
| **Web Crypto API** | Native low-level browser engine executing `crypto.subtle` operations for key derivation and data ciphers. |

---

### ⚙️ Working Methodology

1. **Initialization:** The application boots, checks for a persistent cryptographic salt matrix, or automatically spawns a new random 16-byte salt if it is a first-time setup.
2. **First-Time Registration:** The local user creates a hashed administrative profile bound uniquely to that specific machine's browser container.
3. **Encryption Sequence:** The user inputs a plaintext payload and a Master Key. JavaScript handles PBKDF2 iteration, mixes the salt, attaches a fresh IV, and renders a secure hexadecimal ciphertext string.
4. **Volatile Purge:** Upon closing the browser tab, active screen properties drop instantly. The user must provide their custom admin password to reload the cached strings upon returning.
5. **Shredding Operation:** When the Admin triggers the destruction clause, all tracking keys, memory states, storage matrices, and mathematical salts are completely zeroed out, rendering existing ciphers permanently un-decryptable.

---

### 📌 Applications

* Private text and password credential storage.
* Secure offline message creation for untrusted networks.
* Academic cryptography and cybersecurity mini-projects.
* Practical reference for Web Crypto API implementation.
* Advanced front-end practice for multi-tier state architecture.

---

### 👨‍💻 Developer Information

* **Prepared by:** S. Rohith
* **Project Type:** Cybersecurity / Web Engineering
* **Architecture:** Decentralized Zero-Knowledge Client-Side System
