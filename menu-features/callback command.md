UniMenu uses string commands from a dictionary or config.
But several apps support passing callbacks directly to the menu.
This can be useful when dynamically creating a menu.

|  String command   | Callback    |
| --- | --- |
|  `command = "print('Item 1')"`   |     |
String command:
```python
command = "print('Item 1')"
```

Callback:
```python
def hello_world():
    print("hello world")
command = hello_world
```

#### Setup env
convenience code: if you don't have UniMenu setup in your environment, you can append your UniMenu repo path to the system Path, before running below sample code
```python
import sys
sys.path.append(r"C:\Users\hanne\OneDrive\Documents\repos\openmenu")
```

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

- Some apps (e.g. Blender) pass an argument to the command it tries to run. Adding `*args` to the function fixes any errors.
- not all apps support callback, e.g. Max currently doesn't