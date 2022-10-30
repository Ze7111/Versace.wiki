# Welcome to the Versace-Programing-language wiki!

***

# Getting Started
## Installation
## Windows
- Open powershell
- Paste the following command into powershell and press enter
```powershell
New-Item "$HOME\versace" -ItemType "directory" -Force
Invoke-WebRequest "https://github.com/Ze7111/Versace/releases/latest/download/Windows-Versace-4.6.6.zip" -OutFile "$HOME\versace\versace.zip"
Expand-Archive "$HOME\versace\versace.zip" -DestinationPath "$HOME\versace" -Force
Remove-Item "$HOME\versace\versace.zip" -Force
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$HOME\versace\Windows-Versace-4.6.6", "User")
```
- Once done, restart the terminal or whatever you are using to run versace
- You can now test that versace is installed with `versace -v`
- If that does not work, you can download the zip manually from the releases below and extract it to `C:\Users\<username>\versace\Windows-Versace-4.6.6`

## Linux
- Open terminal
- Paste the following command into terminal and press enter
```bash
mkdir -p $HOME/versace
wget -O $HOME/versace/versace.zip
unzip $HOME/versace/versace.zip -d $HOME/versace
rm $HOME/versace/versace.zip
echo "export PATH=$PATH:$HOME/versace/Linux-Versace-4.6.6" >> $HOME/.bashrc
```
- Once done, restart the terminal or whatever you are using to run versace
- You can now test that versace is installed with `versace -v`
- If that does not work, you can download the zip manually from the releases below and extract it to `$HOME/versace/Linux-Versace-4.6.6`

## Mac
- There is no binary for mac, you will need to install the python file along with the dependencies and use it with python

***

##
- **Type the following command to test run a versace file: (for `windows`)**
```bash
versace example\\example.v 
```
- If you want to decompile a versace file, you can do that by adding `-d` as an argument:
```bash
versace example\\example.v -d
```
- If you want to run a versace file with music and sound effects, you can do that by adding `-m` as an argument:
```bash
versace example\\example.v -m
```
##
- **Type the following command to test run a versace file: (for `Linux`)**
```bash
versace example\\example.v 
```
- If you want to decompile a versace file, you can do that by adding `-d` as an argument:
```bash
versace example\\example.v -d
```
- If you want to run a versace file with music and sound effects, you can do that by adding `-m` as an argument:
```bash
versace example\\example.v -m
```
##
- **Type the following command to test run a versace file: (for `MacOS`)**
```bash
python3 versace.pyc example\\example.v 
```
- If you want to decompile a versace file, you can do that by adding `-d` as an argument:
```bash
python3 versace.pyc example\\example.v -d
```
- If you want to run a versace file with music and sound effects, you can do that by adding `-m` as an argument:
```bash
python3 versace.pyc example\\example.v -m
```

- You can also combine the `-d` and `-m` arguments in any order after the file name.

## Your done with the installation! Now you can start making your own versace files!
## Remember that the file should be in the same directory as the `versace.exe` or `versace` or `versace.py` file.
**OR**
## You can add the install directory to PATH
## Read the rest of the documentation [here](docs/DOCUMENTATION.md)
### If you like this project, please consider giving it a star on GitHub!