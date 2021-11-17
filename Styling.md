## What is styling?
One of this library's main points is it's text coloring and formatting. \
If the default colors and formats do not suit you, you can change most aspects of the Builder through *styling*.

Some sample styling:
```python
{
    "params": {
        "plain": {
            "trailing": "\n-\n",
        },
    },
    "style": {
        "commands": {
            "params": AnsiColor(AnsiColor.RED, AnsiColor.DIM),
        },
    },
}
```
Here we see that Plain Text's `trailing` param and Command List's `params` style are being modified.

## How to style?
Styles are placed under the `build({config: <config>})` dict. \
There are two types of fields: `params` (most values) and `styles` (colors). Each has their respective subdict.

Let's say that we want to change Horizontal Rule's `default_width` param.
* In the `config` dict, we create a dict named `params`.
* Here we add a new dict for each [Term](https://github.com/ThEnderYoshi/help-builder/wiki/Terms#what-are-terms) we want to change, named after their ID. In this case, `rule`.
* Now we add the `default_width` key and set our value to whatever we want.

And we're done! We styled `default_width`.
```python
{  # The config dict
    "params": {  # Params go here...
        "rule": {  # The Horizontal Rule's params...
            "default_width": 42,  # Right here!
        },
    },
}
```
For styles, repeat the same steps, but go in the `style` dict instead of the `params` one.

## Which are the styles?
To see the styles, go to the Terms page, under the [List of Terms](https://github.com/ThEnderYoshi/help-builder/wiki/Terms#list-of-terms) section.
Each term there lists it's Params and Styles.