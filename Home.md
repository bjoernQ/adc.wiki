# Welcome to the adc wiki!

## Extended Syntax for "Input On Device"

Starting with 1.0.2 the "Input On Device" functionality supports an extended syntax.

You can pass anything that is accepted by Android's "input" command when surrounded by backtick characters.

```
This is simple text`tap 300 200` with a tap!
```

If you want a backtick in the text itself use three backtick characters.
```
You can have backtick characters in text like this: ```
```

Newline characters will be removed from what you surround by backticks.
```
This is simple text!`tap 300 200
` With a tap and without a newline sent to the device.
```

You can specify a view's resource id instead of pixel coordinates. (Defaults to the center of that view)
```
`tap @mypackage:id/myid`
```

You can also move the coordinates in percent of the viewbounds
```
`tap @mypackage:id/myid[25,30]`
```

You can specify a view's resource id also with wildcards (* and ? supported)
```
`tap @*package:id/myid`
```

Omitting the package will match the resource id in any package
```
`tap @id/myid`
```
