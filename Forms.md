## Extending designer .ui form with dedicated class
Each form is stored in its own class file eg.: `AssedEd.py`
```python
class AssetEd:
    def __init__(self):
        super().__init__()
        self.dialog = QUiLoader().load("form/asset_ed.ui")
        self.chck: QCheckBox = self.dialog.findChild(QCheckBox, 'active')
        self.chck.setChecked(True)

def asset_ed_exec():
    dlg = AssetEd()
    dlg.dialog.exec()

# ....

asset_new: QPushButton = window.findChild(QPushButton, 'asset_new')
asset_new.clicked.connect(asset_ed_exec)

```

## Lists
As a list is complex component build with a model and a menu you should create new class in form .py file.

In QtCreator you should set: `ContexMenuPolicy: ActionsContextMenu`.

**Menu**
- [Custom menu](https://stackoverflow.com/a/4839906/2689040)
- [Action menu](https://wiki.python.org/moin/PyQt/Handling%20context%20menus)