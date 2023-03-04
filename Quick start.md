Install the UniMenu python module to your python path.

This code sample creates a new menu : `my menu/test`
```python
import unimenu
data = {"label":"my menu", "items": [{"label": "test","command": 'print("hello world")'}]}
unimenu.setup(data)
```





