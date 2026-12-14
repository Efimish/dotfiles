# Windows

How to install Windows and Office:
[Microsoft Activation Scripts](https://massgrave.dev/)

Open PowerShell as Administrator and run:

```bash
# In case winget is not installed, install it
Install-PackageProvider -Name NuGet -Force
Install-Module -Name Microsoft.WinGet.Client -Force -Repository PSGallery
Repair-WinGetPackageManager -Force -Latest

# Install git and chezmoi
winget install -e --id Git.Git
winget install -e --id twpayne.chezmoi

# Init chezmoi with my config and apply it
chezmoi init Efimish --apply

# Install everything from packages.txt
cmd /c 'for /f %i in (packages.txt) do winget install -e --id %i --accept-source-agreements --accept-package-agreements --no-upgrade'
```

## WSL

Open PowerShell as Administrator and run:

```bash
wsl --install
```
