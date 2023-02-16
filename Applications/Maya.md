## Icons
### default icons
Use the default filenames of the icons, same as shelf icon. e.g. `polySphere.png`

To view all default icons, you can use [Maya Icons 1.1.0](https://www.highend3d.com/maya/script/maya-icons-for-maya) NOT TESTED
- also see https://groups.google.com/g/python_inside_maya/c/JPhxEDCgCws

see [cmds.resourceManager](https://download.autodesk.com/us/maya/2011help/CommandsPython/resourceManager.html)
```python
import maya.cmds as cmds
print(cmds.resourceManager(nameFilter="polysphere*"))
# ['polySphere.png', 'polySphere.svg', 'polySphereProj.png', 'polySphereProjLarge.png']
```


### custom icons
Add your icons to the maya env, TODO instructions.
Use the name of your icon.

## custom menu attributes
you can pass custom attributes in the kwargs attribute of the config
see [autodesk maya docs](https://download.autodesk.com/us/maya/2010help/CommandsPython/menu.html) for all attributes
```
label: my_label
command: print("hi")
kwargs:
    allowOptionBoxes: 1
    tearOff: 0
```


---

for developers, see [[DEV-Maya]]