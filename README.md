<div align="center">
  <h1>Install Pipx</h1>
  <p><b>The Ultimate installing infos about Pipx</b></p>
  <p>(Created because im to tired to see the same thing on various repo)</p>
</div>

**Just link it in your code**
```markdowm
[Install Pipx](https://github.com/kauanmezavila/pipx-install/blob/main/README.md)
```

# Install Pipx

Install Pipx if you don't have it:

- [Windows](#windows)
  - [With Scoop](#with-scoop)
  - [withou Scoop](#without-scoop)

- [MacOS](#macos)

- [Linux](#linux)
  - [Without package manager](#without-package-manager)
    - [Using Python Pip](#using-python-pip)
    - [PEP 668](#pep-668)
  - [With package manager](#with-package-manager)
    - [Ubuntu / Debian / Fedora](#ubuntu--debian--fedora)
    - [Arch Linux / Manjaro / EndeavourOS](#arch-linux--manjaro--endeavouros)
    - [openSUSE (Leap / Tumbleweed)](#opensuse-leap--tumbleweed)
    - [RHEL / CentOS / AlmaLinux / Rocky Linux](#rhel--centos--almalinux--rocky-linux)

### Windows

#### With Scoop

```bash
scoop install pipx
pipx ensurepath
```

#### Without Scoop

```bash
py -m pip install --user pipx || python3 -m pip install --user pipx
.\pipx.exe ensurepath
```

### MacOS

```bash
brew install pipx
pipx ensurepath
```

### Linux

#### Without package manager

##### Using python pip

```bash
python3 -m pip install --user pipx
python3 -m pipx ensurepath
```

##### PEP 668

```bash
python3 -m venv ~/.local/share/pipx-venv
~/.local/share/pipx-venv/bin/pip install pipx
ln -s ~/.local/share/pipx-venv/bin/pipx ~/.local/bin/pipx
pipx ensurepath
```

#### With package manager

##### Ubuntu / Debian / Fedora

```bash
sudo apt update
sudo apt install pipx
pipx ensurepath
```

> "You got a mail!" Got an error about venv? Click [Here](#report-001)

##### Arch Linux / Manjaro / EndeavourOS

```bash
sudo pacman -S python-pipx
pipx ensurepath
```

##### openSUSE (Leap / Tumbleweed)

```bash
sudo zypper install python3-pipx
pipx ensurepath
```

##### RHEL / CentOS / AlmaLinux / Rocky Linux

```bash
sudo dnf install pipx
pipx ensurepath
```
