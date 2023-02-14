- You can run Python from `Tools/Scripts/Scripter`
- To make a Python plugin, see the [Krita docs](https://docs.krita.org/en/user_manual/python_scripting/krita_python_plugin_howto.html)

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

note: print doesn't print to the console. This can confuse users when testing unimenu.