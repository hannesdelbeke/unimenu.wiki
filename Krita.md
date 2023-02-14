Tools/Scripts/S
## Icons
  
list all icons in Krita
```python
from PyQt5.QtCore import QDirIterator

it = QDirIterator(":", QDirIterator.Subdirectories)
while it.hasNext():
    name = it.next()
    if name.endswith(".svg"):
        print(name)
```

**TODO** figure out and add instructions how to add custom icons