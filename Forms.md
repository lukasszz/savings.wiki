## Extending designer .ui form with dedicated class

```bash
pyside2-uic form/BudgetEd.ui  > form/BudgetEdUi.py
```

Each form is stored in its own class file eg.: `AssedEd.py`
```python
class BudgetEd(QDialog, Ui_Dialog):

    def __init__(self, obj_id=None, *args, **kwargs):

        super(BudgetEd, self).__init__(*args, **kwargs)
        self.setupUi(self)

# ...
    def act_new(self):
        dlg = BudgetEd()
        dlg.exec()
        self.model.load_data()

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