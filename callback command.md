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

action_node = unimenu.Node(label="hello_world", command=hello_world)
menu_node = unimenu.Node(label="my menu")
menu_node.children = [action_node]
node = menu_node.setup()
```

