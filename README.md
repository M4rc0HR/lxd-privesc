# LXD Privilege Escalation Helper

A simple Bash script that automates privilege escalation via **LXD** when the current user belongs to the `lxd` group.

This technique abuses the ability to create a **privileged container** and mount the host filesystem, resulting in root access on the host.

> ⚠️ **For educational and authorized security testing purposes only**

---

## 📌 Features

- Checks `lxd` group membership
- Imports an LXC image automatically
- Creates a privileged container
- Mounts the host filesystem inside the container
- Spawns an interactive shell
- Clean and user-friendly CLI interface

---

## 🧠 Requirements

- Linux system with **LXD/LXC** installed
- User must belong to the `lxd` group
- A valid LXC image file (`.tar.gz`)
- LXD must be initialized (`lxd init`)
- If LXD is installed via **Snap**, the user HOME directory must be under `/home`

---

## 🚀 Usage

Make the script executable:

```bash
chmod +x lxd-privesc.sh
```

Run the script with an image file:

```bash
./lxd-privesc.sh -i image.tar.gz
```

Help menu
```bash
./lxd-privesc.sh -h
```

Example
```bash
./lxd-privesc.sh -i alpine-v3.23-x86_64.tar.gz
```

---

## Disclaimer

This project is intended strictly for educational purposes and authorized penetration testing.

The author is not responsible for any misuse, damage, or illegal activity performed with this tool.

---

## Author
- M4rc0
- GitHub: https://github.com/M4rc0HR
- Blog: https://m4rc0.vercel.app/
