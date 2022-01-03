## The Lifeinvader social media website
![](https://sleeping-tears.xyz/gta_webbrowser/www_lifeinvader_com.png)

There are three different areas on the website and all data is set with the "SET_DATA_SLOT" method.
_**After data slots have been set the following scaleform function needs to be called or nothing is updated on the page:**_
```
BeginScaleformMovieMethod(scaleform, "UPDATE_TEXT")
EndScaleformMovieMethod()
```
***
#### The data slot 0 is for setting the profile information.
```
BeginScaleformMovieMethod(scaleform, "SET_DATA_SLOT")
PushScaleformMovieMethodParameterInt(0) --data_slot_id
PushScaleformMovieMethodParameterString("Philipp Redel") -- username
PushScaleformMovieMethodParameterInt(10) --profile_image_id
PushScaleformMovieMethodParameterString("IT") -- occupation
PushScaleformMovieMethodParameterString("Single") -- relationship_status
PushScaleformMovieMethodParameterInt(5) --photos_image_id
PushScaleformMovieMethodParameterInt(3) --friends_image_id
PushScaleformMovieMethodParameterInt(8) --stalking_image_id
ScaleformMovieMethodAddParamBool(false) --show_and_enable_backtoprofile_button
ScaleformMovieMethodAddParamBool(false) --enable_photos_button
ScaleformMovieMethodAddParamBool(true) --enable_friends_button
ScaleformMovieMethodAddParamBool(true) --enable_stalking_button
EndScaleformMovieMethod()
```
***
#### The data slot 1 is for setting the error message on the Lifeinvader error page.
![](https://sleeping-tears.xyz/gta_webbrowser/www_lifeinvader_com_error.png)
```
BeginScaleformMovieMethod(scaleform, "SET_DATA_SLOT")
PushScaleformMovieMethodParameterInt(1) --data_slot_id (1 = error message on error page)
PushScaleformMovieMethodParameterString("THIS IS THE ERROR MESSAGE") -- error_message
EndScaleformMovieMethod()
```
***
#### The data slots 2 and 3 are not used.
***
#### The data slots >= 4 are used for displaying all the various other items on the page they get added to their specific location in the order the data slots are set.
There are 4 types of items that can be generated.
* Type 0: A information box in the left sidebar
* Type 1: A message box in the main content section
* Type 2: A friend box in the main content section
* Type 3: A line with text in the main content section
![](https://sleeping-tears.xyz/gta_webbrowser/www_lifeinvader_com_description.png)
***
#### Type 0: A information box in the left sidebar
```
BeginScaleformMovieMethod(scaleform, "SET_DATA_SLOT")
PushScaleformMovieMethodParameterInt(4) --data_slot_id
PushScaleformMovieMethodParameterInt(0) --item type as specified above
PushScaleformMovieMethodParameterString("Family") -- Title
PushScaleformMovieMethodParameterString("No family on Lifeinvader") -- description
PushScaleformMovieMethodParameterInt(2) --image_id
PushScaleformMovieMethodParameterString("0") -- count_as_text
EndScaleformMovieMethod()
```
***
#### Type 1: A message box in the main content section
```
BeginScaleformMovieMethod(scaleform, "SET_DATA_SLOT")
PushScaleformMovieMethodParameterInt(5) --data_slot_id
PushScaleformMovieMethodParameterInt(1) --item type as specified above
PushScaleformMovieMethodParameterString("NAME") -- username
PushScaleformMovieMethodParameterString("posted an update") -- small_text_below_username
PushScaleformMovieMethodParameterString("MESSAGE") -- post_message_can_contain_newlines
PushScaleformMovieMethodParameterInt(5) -- image_id
ScaleformMovieMethodAddParamBool(false) --is_message_clickable_or_not
EndScaleformMovieMethod()
```
***
#### Type 2: A friend box in the main content section
```
BeginScaleformMovieMethod(scaleform, "SET_DATA_SLOT")
PushScaleformMovieMethodParameterInt(6) --data_slot_id
PushScaleformMovieMethodParameterInt(2) --item type as specified above
PushScaleformMovieMethodParameterString("NAME") -- username
PushScaleformMovieMethodParameterString("MESSAGE") -- post_message_can_contain_newlines
PushScaleformMovieMethodParameterInt(5) -- image_id
ScaleformMovieMethodAddParamBool(false) --is_box_clickable_or_not
EndScaleformMovieMethod()
```
***
#### Type 3: A line with text in the main content section
```
BeginScaleformMovieMethod(scaleform, "SET_DATA_SLOT")
PushScaleformMovieMethodParameterInt(7) --data_slot_id
PushScaleformMovieMethodParameterInt(3) --item type as specified above
PushScaleformMovieMethodParameterString("MESSAGE") -- text_to_display
EndScaleformMovieMethod()
```