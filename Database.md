Package for maintaining database: savings/db.

To create new empty db:
```python
from db import engine, Base
from db.model import *
Base.metadata.create_all(engine)
```