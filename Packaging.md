## pyInstaller

## Preapartion
1. First run to create .spec: `pyinstaller savings.py`
2. add "hidden_imports": ["PySide2.QtXml"] to spec file.


## Next builds
`pyinstaller savings.spec`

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