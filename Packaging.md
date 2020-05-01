## pyInstaller + fpm

### Preapartion
1. First run to create .spec: `pyinstaller savings.py`
2. add "hidden_imports": ["PySide2.QtXml"] to spec file.
3. mkdir target (for the rpm)

### Builds Linux
1. build executable for current platfrom `pyinstaller savings.spec`
2. mv dist/savings dist/opt/savings
2. rpm
```bash 
(venv) [lukasz@rademenes savings]$ fpm -s dir --log error --rpm-rpmbuild-define "_build_id_links none" -C dist -n savings -v 0.0.0 --vendor lukasszz -t rpm -p /home/lukasz/workspace/savings/target/savings.rpm
```

### Builds Windows
Install Inno setup
(once there were problems so I recreated venv and install requirements without package version specyfied)

1. `savings>pyinstaller savings.spec`
2. The result is in dist/ 
3. Open and compile `windows-setup-inno.iss`

## fbs
`src/build/settings/base.json`
```
"hidden_imports": ["PySide2.QtXml"]
```

In fedora system there is a problem in generating and further installing the rpm. Installing the rpm gives the error:

Modify: `savings2/venv/lib/python3.7/site-packages/fbs/installer/linux.py`
```python
   args = [

     '--rpm-rpmbuild-define', '\"_build_id_links none\"',
    ]
```
https://github.com/jordansissel/fpm/issues/1503

```bash
$ fbs freeze
$ fpm -s dir --log error --rpm-rpmbuild-define "_build_id_links none" -C /home/lukasz/workspace/savings2/target/installer -n savings -v 0.0.0 --vendor lukasszz -t rpm -p /home/lukasz/workspace/savings2/target/Savings.rpm
```