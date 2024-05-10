### Startup  
To automate menu creation on startup, you can:
- run a script on startup from the [startup folder](https://docs.blender.org/manual/en/dev/advanced/blender_directory_layout.html#path-layout) `./scripts/startup/*.py`
- create an add-on to auto run on menu creation on startup when the add-on is loaded. (recommended way for cleaner environment management)

### Icon
#### default icons
1. use the build in [icon viewer](https://docs.blender.org/manual/en/latest/addons/development/icon_viewer.html) to get the names of all available icons.
2. use these names in UniMenu. (see [sample yaml](https://github.com/hannesdelbeke/unimenu/blob/main/samples/menu_config_blender.yaml))

#### advanced icons
`icon` can take 
- a default icon name
- a string or pathlib path
- an icon ID integer

see the blender [docs on custom icons](https://docs.blender.org/api/current/bpy.utils.previews.html)

### Tooltip
- Blender [guidelines](https://wiki.blender.org/wiki/Human_Interface_Guidelines/Tooltips) on writing a good tooltip



# TODO
- [ ] add docs url, blender supports right click -> online manual, [see](https://blender.stackexchange.com/questions/91377/adding-a-documentation-reference-for-a-custom-object-attribute)

---
for developers, see [[DEV-Blender]]