In the following, we will present how to create 3D plots using Bokeh.

## Overwiew
- [Custom Extension](#Custom-extension)
    - [SDOF](#SDOF-structure)
        - [2D coords](#2D-coordinates)
        - [mass](#Mass)
        - [spring](#Spring)
        - [dashpot](#Dashpot)
    - [Supports](#Supports)
    - [Vectors](#Vectors)
- [Bokeh elements](#Bokeh-elements)
    - [slider](#slider)
    - [buttons](#buttons)
    - [play/pause buttons](#playpause)
    - [figure](#figures)
        - [pan](#pan)
        - [reset](#reset)
        - [hover](#hover)
        - [wheelzoom](#wheelzoom)
        - [yzoom_in / yzoom_out](#yzoom)
        - [svg save](#svg-save)

## Custom Extension
Since Bokeh does not fully support 3D plots, it is necessary to extend Bokeh by creating custom user extensions. In order to create 3D plots, we have to use the Surface3d custom model.