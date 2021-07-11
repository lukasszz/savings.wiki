## General information about build procedure

Command-line scripts for building binaries and installers:
- build/linux_rpm_build.sh
- build/windows_exe_build.bat

It uses:
- pyInstaller
- fpm (for linux rpm)
- Inno Setup (for Windows)

The default .spec file was created with `pyinstaller savings.py`, and was adjusted.
The setups are placed in the target dir.

In fedora system there is a problem in generating and further installing the rpm. Installing the rpm gives the error:

Modify: `savings2/venv/lib/python3.7/site-packages/fbs/installer/linux.py`
```python
   args = [

     '--rpm-rpmbuild-define', '\"_build_id_links none\"',
    ]
```
https://github.com/jordansissel/fpm/issues/1503


## Linux

Install tools (Fedora):
```bash
dnf install ruby-devel gcc make rpm-build libffi-devel
gem install --no-document fpm
```

Requires to checkout whole project and create `venv` in the project root.
```bash
cd build
./linux_rpm_build.sh
```

## Windows
Install Inno setup
(once there were problems so I recreated venv and install requirements without package version specyfied)

0. `cd build`
1. `pyinstaller savings.spec`
2. The result is in dist/ 
3. Open and compile `windows-setup-inno.iss`
4. Result is in target
