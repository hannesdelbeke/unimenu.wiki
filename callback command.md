UniMenu uses string commands from a dict / config.
But several apps also support passing callbacks directly to the menu.
This can be usefull when dynamically creating a menu.

## Creating a menu from a string command
```python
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
import unimenu

def hello_world():
    print("hello world")

config = {}
node = unimenu.load(config)
node.name = 'hello_world'
node.command = hello_world
app_node = node.setup()
```

