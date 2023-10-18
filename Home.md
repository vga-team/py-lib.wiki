The `vga` python helper library provides Python based APIs to create Visualizations for Geospatial Analytics (VGA). 

# Installation
In terminal
```sh
pip install git+https://github.com/vga-team/python-helper.git
```
Or in Jupyter Notebook
```
! pip install git+https://github.com/vga-team/python-helper.git
```

# Import
```py
import vga
```

# Usage
## Create a new config
```py
my_config = vga.create_config()
```

## Use `canvas` instead of `svg`
```py
vga.set_prefer_canvas(my_config, true)
```

## Set view
```py
vga.set_view(config=my_config, center=[51, -116], zoom=10)
```

## Enable local files access
```py
vga.set_access_local_files(config=my_config, True)
```

## Import a plugin
A plugin needs to be imported before it is used.
```py
vga.import_plugin(config=my_config, name='plugin-name', url="url-of-the-plugin")
```
## Add a plugin into the vis
```py
my_plugin = vga.add_plugin(config=my_config, name='plugin-name', container='sidebar', props={}, container_props={})
```
- Here the `name` should match the `name` property set by `import_plugin` function.  
- The `container` property is optional, and it defaults to `''`, which means it would not show up as a control. Available options are `''`, `'sidebar'`, and `'main'`. 
- The `props` property is optional. It is for props that need to be passed into the plugin.
- The `container_props` property is optional. It is for porps of the container.

The optional properties can be set later by using the corresponding functions described below.
- To set `container`:
  ```py
  vga.set_plugin_container(plugin=my_plugin, container='sidebar')
  ```
- To set `props`:
  ```py
  vga.set_plugin_props(plugin=my_plugin, props={})
  ```
- To set `container_props`:
  ```py
  set_plugin_container_props(plugin=my_plugin, container_props={})
  ```

## Export the config
### As JSON
```py
import json

print(json.dumps(my_config))
```

### As URL
```py
print(vga.generate_vis_url(my_config))
```