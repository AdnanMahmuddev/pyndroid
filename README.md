# pynDroid — Python 3 for Magisk

pynDroid is a Magisk module that installs **Python 3 with the full Standard Library (STDLIB)** directly into Android.  
No Termux required — true system-level Python for automation, development, and Magisk modules.

---

## ✨ Features

- ✅ System-level Python 3 (Magisk based)
- ✅ Full Python Standard Library included
- ✅ Compatible with Magisk scripts & modules
- ✅ pip & executable wrapper support
- ✅ Lightweight, minimal dependency footprint
- ❌ Not intended to replace Termux

---

## 📥 Installation

1. Download the latest ZIP from **Releases**
2. Open **Magisk Manager → Modules**
3. Select **Install from Storage**
4. Choose the ZIP file
5. Let installation finish
6. **Reboot**

---

## 🚀 Usage

### Run Python
```sh
su -c python3
```

### Install pip
```sh
su -c python3 -m ensurepip
```

### Use pip
```sh
su -c python3 -m pip
```

### Update executable PATH wrappers
```sh
su -c pyndroid-update-bin
```

This will:

- Detect executables installed by pip/pipx  
- Create wrappers inside system bin path  
- Remove outdated wrappers  

> **Reboot after running**

---

## 🛠️ Build from Source

### Setup environment
```sh
python -m venv .venv
. .venv/bin/activate
pip install -r scripts/requirements.txt
```

### Build module
```sh
python scripts/build.py
```

Artifacts will be in `dist/`

Build system handles:

- Downloading CPython  
- Android cross-compiling  
- Packaging Magisk module  

Build config: `build.toml`

---

## ❓ Why not Termux?

pynDroid serves a different purpose:

| pynDroid | Termux |
|---|---|
| System-level Python | Full Linux environment |
| Magisk-based | User-space app |
| Minimal footprint | Full toolbox |
| For modules & automation | For development shells |

If you need a full Linux shell → **Use Termux**  
If you need lightweight system Python → **Use pynDroid ✅**

---

## 📄 License

MIT — see `LICENSE`.

---


## This project builds upon the work of:

- [Adnan](https://github.com/adnanmahmuddev)

  ## ⭐ Support

Star the repo if you like the project 🌟  
PRs & suggestions welcome!
