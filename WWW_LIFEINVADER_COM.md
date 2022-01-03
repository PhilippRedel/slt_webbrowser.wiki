## The Lifeinvader social media website
![](https://sleeping-tears.xyz/gta_webbrowser/www_lifeinvader_com.png)

There are three different areas on the website and all data is set with the "SET_DATA_SLOT" method.

### Area 1 | Top profile
`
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
`
### Area 2 | Left sidebar
### Area 3 | Main content