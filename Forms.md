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

## ComboBox 
QCombox can have value nad label:
```python
model = QStandardItemModel()
for a in assets:
    item = QStandardItem()
    item.setData(a.id, Qt.UserRole)
    item.setData(a.name, Qt.DisplayRole)
    model.appendRow(item)

comob.setModel(model)
```
set current value:
```python
cidx = dlg.asset.findData(id_)
dlg.asset.setCurrentIndex(cidx)
```

## Lists
As a list is complex component build with a model and a menu you should create new class in form .py file.

In QtCreator you should set: `ContexMenuPolicy: ActionsContextMenu`.

### Model
Direct model for SQL Table with CRUD possibilities:

```python
db = QSqlDatabase.addDatabase("QSQLITE")
db.setDatabaseName("db.sqlite")
if not db.open():
    print("Cannot open the database")
    exit(1)

self.asset_model = QSqlTableModel(db=db)
self.asset_model.setTable("asset")
self.asset_model.setEditStrategy(QSqlTableModel.OnFieldChange)
# model.setEditStrategy(QSqlTableModel.OnRowChange)
# model.setEditStrategy(QSqlTableModel.OnManualSubmit)
self.asset_model.select() # refresh data in the model
```

**Menu**
- [Custom menu](https://stackoverflow.com/a/4839906/2689040)
- [Action menu](https://wiki.python.org/moin/PyQt/Handling%20context%20menus)