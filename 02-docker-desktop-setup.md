# Docker Desktop Setup and Verification

This document logs the installation, configuration, and verification of Docker Desktop for Windows using the WSL 2 backend.

---

## 1. Initial State: Docker Missing

Initially, attempting to run Docker commands resulted in:

```cmd
C:\Users\Shiva Balan K>docker version
'docker' is not recognized as an internal or external command,
operable program or batch file.
```

---

## 2. Choosing the Correct Version

The system specifications are:
- **Processor**: Intel Core i5-13420H (64-bit x64 architecture)
- **RAM**: 16 GB
- **OS**: Windows 11 Home Single Language

For this CPU, the correct version is **Docker Desktop for Windows (AMD64 / x86_64)**.

---

## 3. Installing Docker Desktop

During installation, the following critical configurations were enabled:
* **Use WSL 2 instead of Hyper-V** (checked by default for better performance and resource isolation)
* **WSL Ubuntu Integration** enabled under Docker Desktop Settings:
  - Open **Docker Desktop**
  - Navigate to **Settings** → **Resources** → **WSL Integration**
  - Toggle **Enable integration with my default WSL distro** (Ubuntu)
  - Click **Apply & Restart**

---

## 4. Verifying Docker Engine

After the Docker daemon (Server) started, verification commands were executed.

### Docker Client & Server Version Check
```cmd
C:\Users\Shiva Balan K>docker version
Client:
 Version:           29.5.3
 API version:       1.54
 Go version:        go1.26.4
 Git commit:        d1c06ef
 Built:             Wed Jun  3 18:03:06 2026
 OS/Arch:           windows/amd64
 Context:           desktop-linux

Server: Docker Desktop 4.78.0 (229452)
 Engine:
  Version:          29.5.3
  API version:      1.54 (minimum version 1.40)
  Go version:       go1.26.4
  Git commit:       285b471
  Built:            Wed Jun  3 17:59:56 2026
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          v2.2.4
  GitCommit:        193637f7ee8ae5f5aa5248f49e7baa3e6164966e
 runc:
  Version:          1.3.5
  GitCommit:        v1.3.5-0-g488fc13e
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0
```

### Checking Running Containers
```cmd
C:\Users\Shiva Balan K>docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
No containers were running initially, confirming a clean, functional Docker environment.
