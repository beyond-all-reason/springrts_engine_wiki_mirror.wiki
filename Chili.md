[Wiki](Main_Page "wikilink") \<

## Chili UI

Chili is Springs very own GUI framework. It's a flexible, class based
framework which allows you to create great looking GUIs very quickly.
See [Screenshots](Chili:ScreenShots "wikilink").

### Learning Chili

  - [Chili Tutorial](Chili:Tutorial "wikilink")
  - [Examples of Chili widgets](Chili:Examples "wikilink")

Before working with Chili, it is strongly recommended to be familiar
with using [Lua in Spring](Lua_Scripting "wikilink"), in particular with
writing simple widgets.

### Including Chili

  - [Adding Chili to a game](Chili:Adding_To_Game "wikilink")
  - [Hiding Springs default
    GUI](Chili:Hiding_The_Default_GUI "wikilink")

## Documentation: Chili Component Hierarchy

The Chili framework is object orientated, and each different component
is a class. The hierarchy of components, which is documented
[here](https://gajop.github.io/chiliui/index.html), is as follows:

[`Object`](https://gajop.github.io/chiliui/modules/controls.object.html)
`|_ `[`Screen`](https://gajop.github.io/chiliui/modules/controls.screen.html)
`|_ `[`Control`](https://gajop.github.io/chiliui/modules/controls.control.html)
` |_ `[`Button`](https://gajop.github.io/chiliui/modules/controls.button.html)
` |_ `[`Checkbox`](https://gajop.github.io/chiliui/modules/controls.checkbox.html)
` |_ `[`ColorBars`](https://gajop.github.io/chiliui/modules/controls.checkbox.html)
` |_ `[`ComboBox`](https://gajop.github.io/chiliui/modules/controls.combobox.html)
` |_ `[`EditBox`](https://gajop.github.io/chiliui/modules/controls.editbox.html)
` |_ `[`Font`](https://gajop.github.io/chiliui/modules/controls.font.html)
` |_ `[`Label`](https://gajop.github.io/chiliui/modules/controls.label.html)
` |_ `[`LayoutPanel`](https://gajop.github.io/chiliui/modules/controls.layoutpanel.html)
`   |_ `[`ImageListView`](https://gajop.github.io/chiliui/modules/controls.imagelistview.html)
`   |_ `[`Grid`](https://gajop.github.io/chiliui/modules/controls.grid.html)
`   |_ `[`StackPanel`](https://gajop.github.io/chiliui/modules/controls.stackpanel.html)
`   |_ `[`TabPanel`](https://gajop.github.io/chiliui/modules/controls.tabpanel.html)
` |_ `[`Line`](https://gajop.github.io/chiliui/modules/controls.line.html)
` |_ `[`Image`](https://gajop.github.io/chiliui/modules/controls.image.html)
` |_ `[`MultiProgressBar`](https://gajop.github.io/chiliui/modules/controls.multiprogressbar.html)
` |_ `[`Panel`](https://gajop.github.io/chiliui/modules/controls.panel.html)
` |_ `[`ProgressBar`](https://gajop.github.io/chiliui/modules/controls.progressbar.html)
` |_ `[`Scale`](https://gajop.github.io/chiliui/modules/controls.scale.html)
` |_ `[`ScrollPanel`](https://gajop.github.io/chiliui/modules/controls.scrollpanel.html)
` |_ `[`TextBox`](https://gajop.github.io/chiliui/modules/controls.textbox.html)
` |_ `[`TrackBar`](https://gajop.github.io/chiliui/modules/controls.trackbar.html)
` |_ `[`TreeView`](https://gajop.github.io/chiliui/modules/controls.treeview.html)
`  |_ TreeViewNode`
` |_ `[`Window`](https://gajop.github.io/chiliui/modules/controls.window.html)

Viewing the diagram as a tree, each component inherits from its parent
in the tree. In practice, this means each component has the
properties/functionality of its own type, and also of all components
found upwards from it in the tree. For example, a Grid has it's own
properties, but also has those of a LayoutPanel, Control and Object.

## Skinning Chili

Start with your desired `skin.lua`.

An example button skin will look like this:

``` lua
skin.positive_button = {
  clone     = "window";

  TileImageBK = ":cl:tech_button_bright_small_bk.png",
  TileImageFG = ":cl:tech_button_bright_small_fg.png",

  tiles = {40, 40, 40, 40}, --// tile widths: left,top,right,bottom
  padding = {10, 10, 10, 10},

  backgroundColor = {0.50, 0.50, 0.50, 0.65},
  focusColor  = {0.50, 0.50, 0.50, 0.9},
  borderColor = {0.50, 0.50, 0.50, 0.15},

  DrawControl = DrawButton,
}
```

  - `TileImageBK` - This image will be the background of your control.
    Alpha values indicate transparency, and color values you will be
    multiplied with `backgroundColor`

<!-- end list -->

  - `TileImageFG` - This image will be the foreground (drawn over
    background) of your control. Alpha values indicate transparency, and
    color values you will be multiplied with `borderColor`

<!-- end list -->

  - `tiles` - This image will be the background of your control. Alpha
    values indicate transparency, and color values you will be
    multiplied with `backgroundColor`

<!-- end list -->

  - `padding` - This image will be the background of your control. Alpha
    values indicate transparency, and color values you will be
    multiplied with `backgroundColor`

<!-- end list -->

  - `backgroundColor` - This image will be the background of your
    control. Alpha values indicate transparency, and color values you
    will be multiplied with `backgroundColor`

<!-- end list -->

  - `focusColor` - This image will be the background of your control.
    Alpha values indicate transparency, and color values you will be
    multiplied with `backgroundColor`

<!-- end list -->

  - `borderColor` - This image will be the background of your control.
    Alpha values indicate transparency, and color values you will be
    multiplied with `backgroundColor`

[Category:Libraries](Category:Libraries "wikilink")