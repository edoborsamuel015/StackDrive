
# StackDrive - Decentralized Cloud Storage – Smart Contract

A Clarity smart contract that implements a decentralized cloud-storage registry on the Stacks blockchain.
It allows users to upload file metadata, manage ownership, control permissions, and retrieve stored information — all in a trustless and verifiable way.

---

## ✨ Features

### 🔐 File Management

* **Upload file metadata** (name, size, timestamp)
* **Update file metadata** (only by the file owner)
* **Delete files** (only by the file owner)
* **Transfer file ownership** to another principal

### 👥 Permission Control

* **Grant view/access permissions** to other principals
* **Revoke permissions**
* Prevents granting/revoking permissions to the owner themselves

### 📊 Storage Tracking

* Maintains a counter for total files
* Provides read-only queries for file information and stats

---

## 📁 Data Structures

### **files**

Stores metadata for each uploaded file:

```clarity
{
  owner: principal,
  name: (string-ascii 64),
  size: uint,
  created-at: uint
}
```

### **file-permissions**

Stores per-user access permissions:

```clarity
{
  permission: bool
}
```

---

## 🚀 Public Functions

### **upload-file (name size)**

Creates a new file entry.
Validations:

* Name must be non-empty and ≤ 64 chars
* Size must be > 0 and < 1GB (1,000,000,000 bytes)

Returns: `(ok file-id)`

---

### **update-file (file-id new-name new-size)**

Updates metadata of an existing file.
Owner-only.

---

### **delete-file (file-id)**

Deletes a file.
Owner-only.

---

### **transfer-file-ownership (file-id new-owner)**

Moves file ownership to another principal.

---

### **grant-permission (file-id permission recipient)**

Allows the file owner to grant or revoke permissions for another user.

---

### **revoke-permission (file-id user)**

Removes user’s permission to access a file.

---

## 🔍 Read-Only Functions

### **get-total-files**

Returns:

```clarity
(ok uint)
```

### **get-file-info (file-id)**

Returns metadata for the given file ID if found.

---

## 🧱 Internal Helpers

* **file-exists** — checks if a file is registered
* **get-owner-file** — validates file ownership
* **get-file-size-by-owner** — returns size or zero

---

## 🛡️ Error Codes

| Error Code | Meaning                      |
| ---------- | ---------------------------- |
| `u100`     | Owner-only access required   |
| `u101`     | File not found               |
| `u102`     | Already exists               |
| `u103`     | Invalid file name            |
| `u104`     | Invalid file size            |
| `u105`     | Unauthorized                 |
| `u106`     | Invalid permission recipient |

---

## 🛠️ How It Works

1. Each upload increments a global counter
2. Permissions map links `file-id → principal → bool`
3. Ownership is enforced for all update/delete operations
4. Data exists only as metadata — actual storage is off-chain or decentralized (e.g., IPFS, Arweave), depending on integration

---

## 📌 Notes for Integration

* This contract **does not store file content**, only metadata and permissions.
* Your frontend or backend should handle:

  * File uploading to decentralized storage
  * Syncing real file hashes with this contract
* Use `stacks-block-height` to timestamp file uploads on-chain.

---
