# keep the ios style buttons, set custom view into the top:

with the start of : 
```
 StyledDialog.buildIosAlert(...)  or StyledDialog.buildIosAlertVertical( ...)
```
then set a custom viewholder:

```
.setCustomContentHolder(new CustomContentHolder(this))
```

the viewholder must extends SuperLvHolder.

# custom all the view:

> the common dialog style settings are still fuctional.

```
StyledDialog.buildCustom(customView, Gravity.CENTER)
```

