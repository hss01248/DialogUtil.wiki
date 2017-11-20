# ios  style - loading

```
buildLoading( )
buildLoading( CharSequence msg)

updateLoadingMsg(final String msg)
```

 ![loading-common](https://github.com/hss01248/DialogUtil/blob/master/img0/loading-common.jpg)

# android style-loading

```
buildMdLoading( )
buildMdLoading( CharSequence msg) 

updateLoadingMsg(final String msg)
```

  ![loading](https://github.com/hss01248/DialogUtil/blob/master/img0/loading.jpg)

## ProgressDialog of horizontal

```
buildProgress( CharSequence msg,boolean isHorizontal)


updateProgress(final Dialog dialog, final int progress, final int max, final CharSequence msg, final boolean isHorizontal)
```

 ![progress_h](https://github.com/hss01248/DialogUtil/blob/master/img0/progress_h.jpg)

## ProgressDialog of spinner

 ![progress_c](https://github.com/hss01248/DialogUtil/blob/master/img0/progress_c.jpg)

# AlertDialog of appcompat-v7

```
buildMdAlert( CharSequence title, CharSequence msg, MyDialogListener listener)
```

 ![md_alert](https://github.com/hss01248/DialogUtil/blob/master/img0/md_alert.jpg)

```
buildMdInput(CharSequence title, CharSequence hint1, CharSequence hint2,
                                          CharSequence firstTxt, CharSequence secondTxt, MyDialogListener listener)
```

 ![md_input](https://github.com/hss01248/DialogUtil/blob/master/img0/input_Android.jpg)

```
buildMdSingleChoose( CharSequence title, int defaultChosen, CharSequence[] words, MyItemDialogListener listener)
```

 ![md_single_choose](https://github.com/hss01248/DialogUtil/blob/master/img0/md_single_choose.jpg)

```
buildMdMultiChoose( CharSequence title, CharSequence[] words, List<Integer> selectedIndexs, MyDialogListener btnListener)
```

 ![md_multi_choose](https://github.com/hss01248/DialogUtil/blob/master/img0/md_multi_choose.jpg)





# ios style

## ios alert
```
buildIosAlert( CharSequence title, CharSequence msg, MyDialogListener listener)
```

 ![ios_alert](https://github.com/hss01248/DialogUtil/blob/master/img0/ios_alert.jpg)


## ios alert Vertical
```
buildIosAlertVertical( CharSequence title, CharSequence msg, MyDialogListener listener) 
```

 ![ios_alert_v](https://github.com/hss01248/DialogUtil/blob/master/img0/ios_alert_v.jpg)

## input
```
buildNormalInput( CharSequence title, CharSequence hint1, CharSequence hint2, CharSequence firstTxt, CharSequence secondTxt, MyDialogListener listener
```

 ![ios_input](https://github.com/hss01248/DialogUtil/blob/master/img0/ios_input.jpg)


## Ios Single Choose
```
buildIosSingleChoose( List<? extends CharSequence> words, MyItemDialogListener listener)
```

 ![ios_centerlist](https://github.com/hss01248/DialogUtil/blob/master/img0/ios_centerlist.jpg)

## ios bottom item dialog
```
buildBottomItemDialog( List<? extends CharSequence> words, CharSequence bottomTxt, MyItemDialogListener listener)
```

 ![ios_bottom](https://github.com/hss01248/DialogUtil/blob/master/img0/ios_bottom.jpg)



# BottomSheetDialog of material design

## listview 
```
buildBottomSheetLv(CharSequence title, List datas, CharSequence bottomTxt, MyItemDialogListener listener)
```

  ![btnsheet-lv](https://github.com/hss01248/DialogUtil/blob/master/img0/btnsheet-lv.jpg)



## gridview

```
buildBottomSheetGv( CharSequence title, List datas, CharSequence bottomTxt,int columnsNum ,MyItemDialogListener listener)
```

 ![btnsheet-gv](https://github.com/hss01248/DialogUtil/blob/master/img0/btnsheet-gv.jpg)





 gridview pull:

 ![btnsheet-gv-out](https://github.com/hss01248/DialogUtil/blob/master/img0/btnsheet-gv-out.jpg)

# custom view

## show a custom view with ios style buttons:

with the start of : 
```
 StyledDialog.buildIosAlert(...)  or StyledDialog.buildIosAlertVertical( ...)
```
then set a custom viewholder:

```
.setCustomContentHolder(new CustomContentHolder(this))
```

![customview_with_btn](https://github.com/hss01248/DialogUtil/blob/master/img0/customview_with_btn.jpg)


## show a complete custom view:
( the demo below contains a webview)

```
 ViewGroup customView = (ViewGroup) View.inflate(this,R.layout.customview,null);
final ConfigBean bean = StyledDialog.buildCustom(customView, Gravity.CENTER);
final Dialog dialog1 =   bean.show();
```

 ![customview-webview](https://github.com/hss01248/DialogUtil/blob/master/img0/customview-webview.jpg)

