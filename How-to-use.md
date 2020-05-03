# Basic Dialog
<table>
<tr>
    <th>Setter</th>
    <th>Ex) 1</th>
    <th>Ex) 2</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><b>.setTitle(String title)</b></td>
    <td>.setTitle("Hello")</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setTitle(String title, boolean isBold)</b></td>
    <td>.setTitle("Hello", false)</td>
    <td>-</td>
    <td>null, true</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setContent(String message)</b></td>
    <td>.setContent("This is Simple Dialog :)")</td>
    <td>-</td>
    <td>null</td>
    <td>Message cannot be empty</td>
  </tr>
  <tr>
    <td><b>.setContent(String message, Integer paddingLeftDp)</b></td>
    <td>.setContent("This is Simple Dialog :)", 3)</td>
    <td>-</td>
    <td>null, null</td>
    <td>Message cannot be empty</td>
  </tr>
  <tr>
    <td><b>.setPermanentCheck(String preferenceName, String preferenceKey)</b></td>
    <td>.setPermanentCheck(Pref.PREFERENCE_NAME, Pref.KEY_FIRST_WELCOME)</td>
    <td>-</td>
    <td>null, null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckText(String message)</b></td>
    <td>.setBtnPermanentCheckText("Don't ask again")</td>
    <td>-</td>
    <td>"Don't show again"</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckText(String message, boolean isBold)</b></td>
    <td>.setBtnPermanentCheckText("Don't ask again", true)</td>
    <td>-</td>
    <td>"Don't show again", false</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckTextSizeDp(int textSizeDp)</b></td>
    <td>.setBtnPermanentCheckTextSizeDp(11)</td>
    <td>-</td>
    <td>13</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmText(String message)</b></td>
    <td>.setBtnConfirmText("Confirm")</td>
    <td>.setBtnConfirmText( getString(R.string.text_confirm) )</td>
    <td>"Confirm"</td>
    <td>Unnecessary (Automatically will be set)</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmText(String message, boolean isBold)</b></td>
    <td>.setBtnConfirmText("Confirm", false)</td>
    <td>.setBtnConfirmText( getString(R.string.text_confirm), false )</td>
    <td>"Confirm", true</td>
    <td>Unnecessary (Automatically will be set)</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextSizeDp(int textSizeInDp)</b></td>
    <td>.setBtnConfirmTextSizeDp(15)</td>
    <td>-</td>
    <td>14</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextColor(Integer color)</b></td>
    <td>.setBtnConfirmTextColor(R.color.btnConfirmColor)</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextColor(String color)</b></td>
    <td>.setBtnConfirmTextColor("#333333")</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onConfirm(BtnCallback callback)</b></td>
    <td>.onConfirm(new SimpleDialog.BtnCallback() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (will be dismissed)</td>
  </tr>
  <tr>
    <td><b>.onConfirm(BtnCallbackWithPermanentCheck callback)</b></td>
    <td>.onConfirm(new SimpleDialog.BtnCallbackWithPermanentCheck() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which, boolean isPermanentChecked) {
                                if( isPermanentChecked )
                                    // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (If you don't want to show again if checkbox is checked, simply use showIfPermanentValueIsFalse() instead of just show())</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelText(String message)</b></td>
    <td>.setBtnCancelText("Cancel")</td>
    <td>.setBtnCancelText( getString(R.string.text_cancel) )</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelText(String message, boolean isBold)</b></td>
    <td>.setBtnCancelText("Cancel", false)</td>
    <td>.setBtnCancelText( getString(R.string.text_cancel), false )</td>
    <td>null, true</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextSizeDp(int textSizeInDp)</b></td>
    <td>.setBtnCancelTextSizeDp(15)</td>
    <td>-</td>
    <td>14</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextColor(Integer color)</b></td>
    <td>.setBtnCancelTextColor(R.color.btnCancelColor)</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextColor(String color)</b></td>
    <td>.setBtnCancelTextColor("#333333")</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onCancel(BtnCallback callback)</b></td>
    <td>.onCancel(new SimpleDialog.BtnCallback() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (will be dismissed)</td>
  </tr>
</table>




# Loading Dialog
* `.setTitle` is unavailable when you use Progress Dialog
* `.showProgress` must be set as `true`
* CancelButton is default
<table>
<tr>
    <th>Setter</th>
    <th>Ex) 1</th>
    <th>Ex) 2</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><b>.setContent(String message)</b></td>
    <td>.setContent("This is Simple Dialog :)")</td>
    <td>-</td>
    <td>null</td>
    <td>Message cannot be empty</td>
  </tr>
  <tr>
    <td><b>.setContent(String message, Integer paddingLeftDp)</b></td>
    <td>.setContent("This is Simple Dialog :)", 3)</td>
    <td>-</td>
    <td>null, null</td>
    <td>Message cannot be empty</td>
  </tr>
  <tr>
    <td><b>.showProgress(boolean showProgress)</b></td>
    <td>.showProgress(true)</td>
    <td>-</td>
    <td>false</td>
    <td>Must be set as true, if you want to show Progress Dialog</td>
  </tr>
  <tr>
    <td><b>.setProgressGIF(Object customProgressGIF)</b></td>
    <td>.setProgressGIF(R.raw.simple_dialog_progress_default)</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary ( Use GIF file in <i>raw</i> directory )</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelText(String message)</b></td>
    <td>.setBtnCancelText("Cancel")</td>
    <td>.setBtnCancelText( getString(R.string.text_cancel) )</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelText(String message, boolean isBold)</b></td>
    <td>.setBtnCancelText("Cancel", false)</td>
    <td>.setBtnCancelText( getString(R.string.text_cancel), false )</td>
    <td>null, true</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextSizeDp(int textSizeInDp)</b></td>
    <td>.setBtnCancelTextSizeDp(15)</td>
    <td>-</td>
    <td>14</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextColor(Integer color)</b></td>
    <td>.setBtnCancelTextColor(R.color.btnCancelColor)</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextColor(String color)</b></td>
    <td>.setBtnCancelTextColor("#333333")</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onCancel(BtnCallback callback)</b></td>
    <td>.onCancel(new SimpleDialog.BtnCallback() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (will be dismissed)</td>
  </tr>
</table>



# Selection Dialog
* default value for paddingLeftDp is 14
<table>
<tr>
    <th>Setter</th>
    <th>Ex) 1</th>
    <th>Ex) 2</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><b>.setContentList(List<String> contentList, @Nullable Int paddingLeftDp)</b></td>
    <td>.setContentList( listOf("AAAA", "BBB", "CC") )</td>
    <td>-</td>
    <td>null</td>
    <td>contentList cannot be empty</td>
  </tr>
  <tr>
    <td><b>.onSelect(SelectionCallback callback)</b></td>
    <td>.onSelect(new SelectionCallback {
                            @Override
                            public void onSelect(String option) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>See what user have selected</td>
  </tr>
</table>


# Guide Dialog
* Image is not neccessary
<table>
<tr>
    <th>Setter</th>
    <th>Ex) 1</th>
    <th>Ex) 2</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><b>.setTitle(String title)</b></td>
    <td>.setTitle("Hello")</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setTitle(String title, boolean isBold)</b></td>
    <td>.setTitle("Hello", false)</td>
    <td>-</td>
    <td>null, true</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setContent(String message)</b></td>
    <td>.setContent("This is Simple Dialog :)")</td>
    <td>-</td>
    <td>null</td>
    <td>Message cannot be empty</td>
  </tr>
  <tr>
    <td><b>.setContent(String message, Integer paddingLeftDp)</b></td>
    <td>.setContent("This is Simple Dialog :)", 3)</td>
    <td>-</td>
    <td>null, null</td>
    <td>Message cannot be empty</td>
  </tr>
  <tr>
    <td><b>.setGuideImage(int imageId)</b></td>
    <td>.setGuideImage(R.drawable.image_guide_pinch)</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setGuideImage(int imageId, Integer paddingDp)</b></td>
    <td>.setGuideImage(R.drawable.image_guide_pinch, 10)</td>
    <td>-</td>
    <td>null, 18</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setGuideImageSizeDp(Integer width, Integer height)</b></td>
    <td>.setGuideImageSizeDp(150, 150)</td>
    <td>-</td>
    <td>null, null</td>
    <td>Unnecessary ( <i>android:scaleType="fitCenter"</i> )</td>
  </tr>
  <tr>
    <td><b>.setPermanentCheck(String preferenceName, String preferenceKey)</b></td>
    <td>.setPermanentCheck(Pref.PREFERENCE_NAME, Pref.KEY_FIRST_WELCOME)</td>
    <td>-</td>
    <td>null, null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckText(String message)</b></td>
    <td>.setBtnPermanentCheckText("Don't ask again")</td>
    <td>-</td>
    <td>"Don't show again"</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckText(String message, boolean isBold)</b></td>
    <td>.setBtnPermanentCheckText("Don't ask again", true)</td>
    <td>-</td>
    <td>"Don't show again", false</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckTextSizeDp(int textSizeDp)</b></td>
    <td>.setBtnPermanentCheckTextSizeDp(11)</td>
    <td>-</td>
    <td>13</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmText(String message)</b></td>
    <td>.setBtnConfirmText("Confirm")</td>
    <td>.setBtnConfirmText( getString(R.string.text_confirm) )</td>
    <td>"Confirm"</td>
    <td>Unnecessary (Automatically will be set)</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmText(String message, boolean isBold)</b></td>
    <td>.setBtnConfirmText("Confirm", false)</td>
    <td>.setBtnConfirmText( getString(R.string.text_confirm), false )</td>
    <td>"Confirm", true</td>
    <td>Unnecessary (Automatically will be set)</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextSizeDp(int textSizeInDp)</b></td>
    <td>.setBtnConfirmTextSizeDp(15)</td>
    <td>-</td>
    <td>14</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextColor(Integer color)</b></td>
    <td>.setBtnConfirmTextColor(R.color.btnConfirmColor)</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextColor(String color)</b></td>
    <td>.setBtnConfirmTextColor("#333333")</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onConfirm(BtnCallback callback)</b></td>
    <td>.onConfirm(new SimpleDialog.BtnCallback() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (will be dismissed)</td>
  </tr>
  <tr>
    <td><b>.onConfirm(BtnCallbackWithPermanentCheck callback)</b></td>
    <td>.onConfirm(new SimpleDialog.BtnCallbackWithPermanentCheck() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which, boolean isPermanentChecked) {
                                if( isPermanentChecked )
                                    // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (If you don't want to show again if checkbox is checked, simply use showIfPermanentValueIsFalse() instead of just show())</td>
  </tr>
</table>



# Custom Dialog
* CustomView is already in ScrollView (If your customView is long enough, it will automatically scroll)
* `PermanentCheckButton` cannot be used with `CancelButton`
* `.setContent`, `.showProgress` are unavailable when you want Custom Dialog
<table>
<tr>
    <th>Setter</th>
    <th>Ex) 1</th>
    <th>Ex) 2</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><b>.setTitle(String title)</b></td>
    <td>.setTitle("Hello")</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setTitle(String title, boolean isBold)</b></td>
    <td>.setTitle("Hello", false)</td>
    <td>-</td>
    <td>null, true</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setCustomView(int layoutRes)</b></td>
    <td>.setCustomView(R.layout.brouding_simple_dialog_test_layout_custom)</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setCustomView(View view)</b></td>
    <td>.setCustomView( (View)myCustomView )</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setPermanentCheck(String preferenceName, String preferenceKey)</b></td>
    <td>.setPermanentCheck(Pref.PREFERENCE_NAME, Pref.KEY_FIRST_WELCOME)</td>
    <td>-</td>
    <td>null, null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckText(String message)</b></td>
    <td>.setBtnPermanentCheckText("Don't ask again")</td>
    <td>-</td>
    <td>"Don't show again"</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckText(String message, boolean isBold)</b></td>
    <td>.setBtnPermanentCheckText("Don't ask again", true)</td>
    <td>-</td>
    <td>"Don't show again", false</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnPermanentCheckTextSizeDp(int textSizeDp)</b></td>
    <td>.setBtnPermanentCheckTextSizeDp(11)</td>
    <td>-</td>
    <td>13</td>
    <td>setPermanentCheck needs to be set</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmText(String message)</b></td>
    <td>.setBtnConfirmText("Confirm")</td>
    <td>.setBtnConfirmText( getString(R.string.text_confirm) )</td>
    <td>"Confirm"</td>
    <td>Unnecessary (Automatically will be set)</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmText(String message, boolean isBold)</b></td>
    <td>.setBtnConfirmText("Confirm", false)</td>
    <td>.setBtnConfirmText( getString(R.string.text_confirm), false )</td>
    <td>"Confirm", true</td>
    <td>Unnecessary (Automatically will be set)</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextSizeDp(int textSizeInDp)</b></td>
    <td>.setBtnConfirmTextSizeDp(15)</td>
    <td>-</td>
    <td>14</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextColor(Integer color)</b></td>
    <td>.setBtnConfirmTextColor(R.color.btnConfirmColor)</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnConfirmTextColor(String color)</b></td>
    <td>.setBtnConfirmTextColor("#333333")</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onConfirm(BtnCallback callback)</b></td>
    <td>.onConfirm(new SimpleDialog.BtnCallback() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (will be dismissed)</td>
  </tr>
  <tr>
    <td><b>.onConfirm(BtnCallbackWithPermanentCheck callback)</b></td>
    <td>.onConfirm(new SimpleDialog.BtnCallbackWithPermanentCheck() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which, boolean isPermanentChecked) {
                                if( isPermanentChecked )
                                    // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (If you don't want to show again if checkbox is checked, simply use showIfPermanentValueIsFalse() instead of just show())</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelText(String message)</b></td>
    <td>.setBtnCancelText("Cancel")</td>
    <td>.setBtnCancelText( getString(R.string.text_cancel) )</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelText(String message, boolean isBold)</b></td>
    <td>.setBtnCancelText("Cancel", false)</td>
    <td>.setBtnCancelText( getString(R.string.text_cancel), false )</td>
    <td>null, true</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextSizeDp(int textSizeInDp)</b></td>
    <td>.setBtnCancelTextSizeDp(15)</td>
    <td>-</td>
    <td>14</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextColor(Integer color)</b></td>
    <td>.setBtnCancelTextColor(R.color.btnCancelColor)</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setBtnCancelTextColor(String color)</b></td>
    <td>.setBtnCancelTextColor("#333333")</td>
    <td>-</td>
    <td>R.color.colorPrimary</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onCancel(BtnCallback callback)</b></td>
    <td>.onCancel(new SimpleDialog.BtnCallback() {
                            @Override
                            public void onClick(@NonNull SimpleDialog dialog, @NonNull SimpleDialog.BtnAction which) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary (will be dismissed)</td>
  </tr>
</table>




# Commons
* All dialogs can use these

<table>
  <tr>
    <th>Setter</th>
    <th>Ex) 1</th>
    <th>Ex) 2</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><b>.setTag(Object tag)</b></td>
    <td>.setTag(Const.NETWORK_ERROR)</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setCancelable(boolean isCancelable)</b></td>
    <td>.setCancelable(true)</td>
    <td>-</td>
    <td>false</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.setCancelableOnTouchOutside(boolean isCancelableOnTouchOutside)</b></td>
    <td>.setCancelableOnTouchOutside(true)</td>
    <td>-</td>
    <td>false</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onDialogCancel(OnDismissListener listener)</b></td>
    <td>.onDialogCancel(new DialogInterface.OnCancelListener() {
    @Override
    public void onCancel(DialogInterface dialog) {
         // Do something
    }
    })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onDialogShow(OnShowListener listener)</b></td>
    <td>.onDialogShow(new DialogInterface.OnShowListener() {
                            @Override
                            public void onShow(DialogInterface dialog) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
  <tr>
    <td><b>.onDialogDismiss(OnDismissListener listener)</b></td>
    <td>.onDialogDismiss(new DialogInterface.OnDismissListener() {
                            @Override
                            public void onDimiss(DialogInterface dialog) {
                                // Do something
                            }
                        })</td>
    <td>-</td>
    <td>null</td>
    <td>Unnecessary</td>
  </tr>
</table>