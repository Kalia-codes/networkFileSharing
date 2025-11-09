# Secure TLS File-Share Server (C++17)

A lightweight, TLS-enabled file transfer system — a small encrypted FTP-like server and client written in modern C++ (POSIX/WinSock + OpenSSL). Supports authenticated clients, concurrent sessions, secure file operations, and server-side auditing.

## Highlights / Capabilities
- TLS encryption (OpenSSL)
- Login + roles (users.txt)
- Multi-user, concurrent sessions (per-client threads)
- File operations: list, upload, download, mkdir, delete
- Audit logging: logs/server.log
- Cross-platform: Linux / WSL / Windows (MSYS2 MinGW64)

## Repository layout
```
project/
 ├─ server.cpp        // TLS server
 ├─ client.cpp        // TLS client
 ├─ server.crt, server.key   // sample test certs
 ├─ server_files/     // files stored on server
 ├─ downloads/        // where client downloads go
 ├─ users.txt         // username:password:role
 └─ logs/server.log   // audit entries
```

## Requirements

### Linux / WSL (Debian/Ubuntu)
```bash
sudo apt install build-essential pkg-config libssl-dev
```

### Fedora / RHEL / CentOS
```bash
sudo dnf install openssl-devel gcc-c++ pkgconf
```

### Windows (MSYS2 MinGW64)
```bash
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-openssl
```

## Development certificate (for testing only)
Generate a self-signed cert:
```bash
openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout server.key -out server.crt -days 365 \
  -subj "/CN=localhost"
```
Client must have `server.crt` to validate the server.

## Building

### Linux / WSL
```bash
g++ -std=c++17 server.cpp -o server -lssl -lcrypto -lpthread
g++ -std=c++17 client.cpp -o client -lssl -lcrypto
```

### Windows (MSYS2 MinGW64)
```bash
g++ -std=c++17 server.cpp -o server.exe -lssl -lcrypto -lws2_32 -lpthread
g++ -std=c++17 client.cpp -o client.exe -lssl -lcrypto -lws2_32
```

## Run
```bash
./server         # or server.exe on Windows
./client         # or client.exe on Windows
```

## Client commands
- LIST — list contents of server root
- GET <remote> — download a file (saved to downloads/)
- PUT <local> [remote] — upload a file to server
- MKDIR <dir> — create folder on server
- RM <path> — delete file or directory on server
- EXIT — end session

Examples:
```
LIST
PUT samples/file.cpp server_files/code.cpp
GET server_files/logo.png
EXIT
```

## User authentication
`users.txt` format:
```
username:password:role
```
Example:
```
admin:admin123:admin
test:abcd:user
```

## Logging
All actions are appended to `logs/server.log` with IP / time / user / action.

## Security notes
- TLS provides confidentiality and integrity.
- For production:
  - Use CA-signed certificates.
  - Restrict permissions on private key files.
  - Hash and salt passwords (bcrypt/argon2) instead of plain text.
  - Validate user-provided paths to prevent directory traversal.
  - Consider rate limiting and stronger auth.

## Roadmap / Next steps
- Transfer resume support
- Persistent DB for user storage
- Qt GUI client
- S3 / cloud backend
- Per-file AES encryption

## Author
Kalia Sahu — Final year capstone on Secure Systems & Network Programming
