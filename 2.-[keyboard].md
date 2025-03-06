# In the `[keyboard]` section:
- Showcasing a complete keyboard config
- Info on where to find all valid values
- Setting layouts & variants
- Setting a model
- Setting keyboard options
- Setting repeat rate and repeat delay

## A complete keyboard config using this guide:
```toml
[keyboard]
layout = "us,bg"
variant = ",phonetic"
model = "pc105"
options = "grp:alt_shift_toggle"
repeat_rate = 25
repeat_delay = 600
```
## Valid values:
All valid values for models, layouts, variants and options can be found in the `/usr/share/X11/xkb/rules/base.lst` file with short explanations to all of them

## Setting keyboard layouts and variants:
Setting keyboard layouts can be done with the `layouts` option, you can set one or multiple layouts separating them with commas. Variants are set with the `variant` option, they are also separated them with commas.

The default layout that awm uses in case nothing is set in the config is `us`.
If no variant is specified, awm will use the default for that layout.

Single layout:
```toml
[keyboard]
layout = "bg"
variant = "phonetic"
```
Multiple layouts:
```toml
[keyboard]
layout = "us,bg,ru"
variant = ",phonetic,"
```
Note that when setting multiple layouts and you want to set a variant for only one of your layouts, you don't have to specify all variants for each layout, instead just use a comma.

## Setting a keyboard model:
Keyboard models can be set with the `model` option, the default value is `pc104`
```toml
[keyboard]
model = "pc105"
```

## Setting keyboard options:
Keyboard options can be used for various things like switching layouts, levels (for specific layouts), control positions etc. They are also comma separated. They are set with the `options` option .
```toml
[keyboard]
options = "grp:alt_shift_toggle"
```
Example shows the option to switch layouts with the Alt+Shift bind.

## Setting Repeat rate and delay:
They are set with the `repeat_rate` and `repeat_delay` options. The default value for repeat rate is 25 and for repeat delay is 600.
```toml
[keyboard]
repeat_rate = 25
repeat_delay = 600
```




