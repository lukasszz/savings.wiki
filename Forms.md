## Extending designer .ui form with dedicated class

```python
class AssetEd:
    def __init__(self):
        super().__init__()
        self.dialog = QUiLoader().load("form/asset_ed.ui")
        self.chck: QCheckBox = self.dialog.findChild(QCheckBox, 'active')
        self.chck.setChecked(True)

    @staticmethod
    def exec():
        dlg = AssetEd()
        dlg.dialog.exec()

# ....

asset_new: QPushButton = window.findChild(QPushButton, 'asset_new')
asset_new.clicked.connect(AssetEd.exec)

```