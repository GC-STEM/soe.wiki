# GC-STEM Isolation Technologies

## Table of Contents <!-- omit from toc -->

1. [Virtual Environments](#virtual-environments)
2. [Virtual Containers](#virtual-containers)
3. [Virtual Machines](#virtual-machines)

## Virtual Environments

## Virtual Containers

## Virtual Machines

### HashiCorp Vagrant

Copy and run the following command block to a terminal window. For help using a terminal, see [**Terminal Basics**](https://github.com/GC-STEM/atlas/wiki/Terminal-Basics).

<!-- ci:command-test id=create-personal-repo fixture=existing-repo expect=repo -->
```powershell
winget install --id HashiCorp.Vagrant --exact --source winget
vagrant --version
```

### Oracle VirtualBox

Copy and run the following command block to a terminal window. For help using a terminal, see [**Terminal Basics**](https://github.com/GC-STEM/atlas/wiki/Terminal-Basics).

<!-- ci:command-test id=create-personal-repo fixture=existing-repo expect=repo -->
```powershell
winget install --id Oracle.VirtualBox --exact --source winget
vboxmanage --version
$vboxManage = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
$vboxVersion = (& $vboxManage --version).Trim() -replace 'r.*$', ''
$packName = "Oracle_VirtualBox_Extension_Pack-$vboxVersion.vbox-extpack"
$packPath = Join-Path $env:TEMP $packName
Invoke-WebRequest "https://download.virtualbox.org/virtualbox/$vboxVersion/$packName" -OutFile $packPath
& $vboxManage extpack install --replace $packPath
& $vboxManage list extpacks
```

<!-- ci:command-test id=create-personal-repo fixture=existing-repo expect=repo -->
```powershell
winget install --id Oracle.VirtualBox --exact --source winget
vboxmanage --version
$vboxManage = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
$vboxVersion = (& $vboxManage --version).Trim() -replace 'r.*$', ''
$packName = "Oracle_VirtualBox_Extension_Pack-$vboxVersion.vbox-extpack"
$packPath = Join-Path $env:TEMP $packName
Invoke-WebRequest "https://download.virtualbox.org/virtualbox/$vboxVersion/$packName" -OutFile $packPath
& $vboxManage extpack install --replace $packPath
& $vboxManage list extpacks
```
