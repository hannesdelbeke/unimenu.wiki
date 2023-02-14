UniMenu uses string commands from a dict / config.
But several apps also support passing callbacks directly to the menu.
This can be usefull when dynamically creating a menu.

## Creating a menu from a string command
```python
import sys
import unimenu

config = {
    "label": "UniMenu",
    "items": [
        {
            "label": "Item 1",
            "command": "print('Item 1')"
        }
    ]
}

app_menu_node = unimenu.setup(config)
```

## Create menu with callback

```python
unimenu
```