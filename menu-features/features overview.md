every item can have several attributes.
The core attributes are **label** and **command**

## Attributes
### callback command
the action to run when clicking the item

### label
the label displayed in the menu for this item. (Don't confuse label with name)

### name
the name used in the code or by the app for this item. Often required to be unique so be carefull !

### icon
name of the icon, or path to the icon, an icon next to the menu entry
TODO do we support QIcons?

### separator
if set to a non False value, this item will be treated as a separator.

### items = children
the child nodes of a menu or submenu.

### parent
Only set in config for the root node. Controls where & how your menu is parented too. Behaviour can differ between apps, depending on implementation!
When you ask the parent of a non-root-menuNode, it'll return the parent MenuNode. But this attribute wont explicitly be saved back to the config.
