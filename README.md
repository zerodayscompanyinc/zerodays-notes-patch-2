# 🛡️ Zerodays Notes | Patch 2

**Local-First. Zero-Knowledge. End-to-End Encrypted.**

Zerodays Notes is a stealth-grade, browser-based note-taking application designed for absolute data privacy. Featuring a sleek, dark-mode Material Design interface, it guarantees that your data never leaves your browser unencrypted. There are no servers, no tracking, and no backdoors.

---

## 🌐 Live Deployments

Access the application instantly via these hosted mirrors:

*   **Primary Mirror:** [https://zerodays-notes-patch-2.vercel.app/](https://zerodays-notes-patch-2.vercel.app/)
*   **Secondary Mirror:** [http://zd.notes.p2.ultimatetool.2bd.net](https://zd.notes.p2.ultimatetool.2bd.net)

*(Note: While the app is hosted online, all encryption and data storage still occur strictly within your local browser's IndexedDB. The server only delivers the static HTML/JS files.)*

---

## ✨ Core Philosophy

In an era of constant data breaches, Zerodays Notes adopts a **Zero-Knowledge architecture**. Your Master Password is never stored. Your notes are encrypted in-memory before being written to your browser's local database, and only decrypted on-the-fly when you unlock the vault. If you don't have the key, the data is mathematically useless gibberish.

---

## 🔐 Cryptographic Architecture

Security isn't an afterthought; it's the foundation. 

- **AES-GCM 256-bit Encryption:** The gold standard in symmetric encryption, used via the native Web Crypto API. All note payloads (text, colors, images) are encrypted.
- **PBKDF2 Key Derivation:** Your Master Password is hashed using PBKDF2 with 100,000 iterations and a random 16-byte salt to derive the AES encryption key. This makes brute-force attacks computationally infeasible.
- **Unique IVs per Save:** Every time a note is saved, a new 12-byte Initialization Vector (IV) is generated, ensuring that identical notes produce completely different ciphertexts.
- **In-Memory Keys:** The derived encryption key exists only in JavaScript memory while the vault is unlocked. Clicking "Lock Vault" or closing the browser purges the key instantly.

---

## 🎨 Design & UI

Built with a **Dark Mode First** philosophy, the UI is easy on the eyes and optimized for focus.

- **Deep Dark Theme:** A carefully crafted palette using dark charcoal surfaces (`#202124`, `#2d2e30`) with crisp light text and a calming blue accent (`#8ab4f8`).
- **Outfit Typography:** Utilizing the 'Outfit' font family for a modern, clean, and highly readable hierarchy.
- **Material Icons:** Intuitive, outlined iconography for seamless navigation.
- **Masonry Grid Layout:** A dynamic, responsive grid that beautifully accommodates notes of varying lengths and image attachments.
- **Responsive Sidebar:** A fixed navigation panel on desktop that seamlessly collapses into a hamburger menu on mobile devices.
- **Interactive Overlays:** Smooth, focus-stealing modals for editing notes and reading the internal guidelines, keeping the main workspace clutter-free.
- **Action Hover States:** Note action buttons (Pin, Archive, Delete, Color) subtly reveal themselves on hover, maintaining a minimalist aesthetic while remaining accessible.

---

## ⚙️ Features & Workflows

### 1. The Vault System (Authentication)
- **First Time Setup:** Users are greeted by the "Initialize Vault" screen. A Master Password (minimum 8 characters) is required twice. This generates the cryptographic salt and test hash stored locally.
- **Unlocking:** Returning users enter their Master Password. The app derives the key, attempts to decrypt the test hash, and grants access only upon success.
- **Locking:** The "Lock Vault" button in the sidebar instantly drops the encryption key from memory and returns to the unlock screen.
- **Wipe & Reset:** If the password is forgotten, the "Wipe Vault & Reset" button permanently deletes the IndexedDB database and cryptographic salts, allowing a fresh start.

### 2. Note Management
- **Create/Edit:** Clicking "Take a note..." opens an expansive modal editor. Notes auto-save when the modal is closed. Empty notes are automatically deleted to prevent clutter.
- **Pinning:** Important notes can be pinned, separating them into a dedicated "PINNED" section at the top of the workspace.
- **Archiving:** Clean up your workspace without deleting. Archived notes are moved to the "Archive" tab and automatically unpinned.
- **Trash & Auto-Purge:** Deleted notes go to the "Trash". The system automatically purges trashed notes that are older than 7 days, or they can be instantly destroyed via "Empty Trash".
- **Rich Attachments:** Add images up to 2MB directly to notes. Images are converted to Base64 and encrypted alongside the text.

### 3. Customization
- **Dynamic Color Coding:** Change the background color of individual notes using the palette popup (available on cards and inside the editor) with 8 bespoke dark-mode-optimized colors.

### 4. Data Portability
- **Export Data:** Downloads a `.json` file containing your notes in **decrypted plaintext**. *Warning: Store this file securely, as it is unencrypted.*
- **Import Data:** Merges a previously exported `.json` file into the current vault. The imported data is immediately re-encrypted using your current vault's active key.

### 5. Multi-Tab Synchronization
- Utilizes the **Broadcast Channel API**. If you have Zerodays Notes open in multiple browser tabs, any changes made in one tab (saving, deleting, archiving) will instantly trigger a UI re-render in all other active tabs, provided they are unlocked.

### 6. In-App Guidelines
- A dedicated "Guidelines & Info" modal built directly into the sidebar, ensuring users always have access to security warnings and operational instructions without needing to reference external documentation.

---

## 🛑 Critical Security Warning

**Zerodays Notes is strictly local.** 

Because there is no server, there is no "Forgot Password" button. If you lose your Master Password, **your data is cryptographically impossible to recover**. The AES-256 encryption standard cannot be broken. Please memorize your password or store it in a secure physical location.

---

## 📦 Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, ES6+ JavaScript
- **Styling:** CSS Custom Properties, Flexbox, CSS Grid
- **Database:** IndexedDB (via [Dexie.js v3.2.4](https://dexie.org/))
- **Cryptography:** Native Web Crypto API
- **Sync:** Broadcast Channel API
