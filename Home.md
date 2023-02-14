# UniMenu (Universal Menu)

UniMenu is a pure python module to add python commands to the menu.
Great for creating menu configs that are shared between applications. E.g. in a VFX or game studio pipeline.

## Feature overview

| App               | Icon | Separator | [[callback command]] ¹ | tooltip | teardown | native UI |
| ----------------- | ---- | --------- | -------------- | ------- | -------- | --------- |
| Maya              | ?    | ✅        | ✅            | ❌      | ✅       | PySide2 & native [menu](https://download.autodesk.com/us/maya/2010help/CommandsPython/menu.html)  |
| Max ²              | TODO    | ✅     | ❌        | TODO    | ?        | PySide2 & native menu   |
| Substance Painter | ?    | ?         | ?              |         | ?        | PySide2  |
| Krita             | ❌   | ?         | ?              | ❌      | ?        | PyQt5  |
| Qt                | ✅   | ✅        | ✅            | ✅      | ✅       | any Qt                                                                                            |
| Marmoset          | ❌    | ❌         | ?              |  ?       | ?        | [UIWindow](https://marmoset.co/python/reference.html#mset.UIWindow)    |
| Blender           | ✅   | ✅        | ?             |         | ?        | GHOST [Menu Operator](https://docs.blender.org/api/current/bpy.types.Menu.html)   |
| Unreal            | ?    | ?         | ?              |         | ?        | Slate [ToolMenuEntry](https://docs.unrealengine.com/5.1/en-US/PythonAPI/class/ToolMenuEntry.html) |

¹ some apps only support string commands, some support passing functions & callbacks.
² ⚠️ Max maintains it's created menu on restart, inconsistent with other apps.
¹²³⁴⁵⁶⁷⁸⁹⁰

### todo
checkbox, e.g. Krita
options, e.g. maya
shortcuts - Krita

- [[Maya]]
- [[Max]]
- [[Blender]]
- [[Krita]]
- [[Marmoset]]
- [[Qt]]  (Pyside PyQt)
- [[Substance Painter]]
