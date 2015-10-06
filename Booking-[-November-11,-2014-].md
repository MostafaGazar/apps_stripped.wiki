Some notes on how to improve Booking for Android, experience and performance:
----
* There are some keys in _manifest.xml_ and _Settings.java_. Constructing keys at runtime from pieces or use bit manipulation like XOR with some string to hide the actual key should be safer:
   * Maps API key: you don't want to make it easy for others to use your quota of daily responses, if I remember correctly some APIs like places had limits.
* _AndroidManifest.xml_: To avoid menu button of shame and other fragmentation related issues consider using `android:targetSdkVersion="21"` in _uses-sdk_ tag.
* Code obfuscation can decrease app size by 1-2 MB (dex file), plus the benefit of hiding your code. I was able to decompile Booking dex and review most of the codebase, check [src_tree.pdf](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/src_tree.pdf).
* Repeated issues in some layout files:
   * It is better to use **4dp and its multiples** (4, 8, 16, 32, ...) to avoid half pixels on different densities. For example 4dp is exactly 4px on mdpi, 3px on ldpi, 6px on hdpi and 8px on xhdpi but 5dp is 3.75px on ldpi and 7.5px on hdpi.
   * Hardcoded test strings (for dates and addresses for example): It is better not to do so in case it was not replaced during runtime with the correct values for whatever reason. You can define specific test strings file to be used during Gradle debug builds and an empty one for release builds. 
   * Make use of ____start, ____end and layout_direction layout attributes instead of duplicating most layouts for Arabic and Hebrew layouts like _margin_start_ will translate to _margin_left_ on LTR devices and _margin_right_ on [RTL](http://android-developers.blogspot.com/2013/03/native-rtl-support-in-android-42.html) devices. It will only work work on 4.2+ so a mix will be needed still.
* _btn_book_now.xml_: It is better to use _Button_ widget directly with custom style, less drawing overhead.
* Support `AppIndexApi`: [https://developer.android.com/reference/com/google/android/gms/appindexing/AppIndexApi.html to drive/increase](https://developer.android.com/reference/com/google/android/gms/appindexing/AppIndexApi.html) user engagements through Google.
* Use `SmartLock for Passwords`:
Can be used to automatically login users to the Android app if they already have a saved credentials in Chrome and vice-versa, [https://developers.google.com/identity/smartlock-passwords/android/](https://developers.google.com/identity/smartlock-passwords/android/)
* _BaseActivity.java_: It is a bit heavy to have all Activities extend from it. There is no obvious reason to call **checkHistoryManagerDatabase** for example in each _Activity_ _onCreate_. Maybe **BookingApplication** is a better place to load history.
* _MessageCenterItemBaseAdapter.java_: Performance wise, it is better to have a final _LayoutInflater_ class field. It is unnecessary to call _LayoutInflater.from(context)_ multiple times in **getView** method. It is not a big deal though because it will most probably be called like 5-7 times based on screen height.
* _Serializer.java_: It is unnecessary to implement **JsonSerializer<T>** (use generics) because all its methods are static. **T** is a type defined by a instance and there are no instances here.
* _UserProfile.java_: Better practice to use [`Patterns.EMAIL_ADDRESS`](http://developer.android.com/reference/android/util/Patterns.html#EMAIL_ADDRESS) instead of private static final String _EMAIL_REG_EXP = "..._
* _SearchEditText.java_: It would be more maintainable to use _SearchView_ (with a menu item) and other platform related search components. **SearchEditText** is also used in couple layouts like _user_credentials_form.xml_ not as search which is awfully misleading. 
   <item
        android:id="@+id/menu_item_search"
        android:actionViewClass="android.widget.SearchView"
        android:icon="@android:drawable/ic_menu_search"
        android:showAsAction="collapseActionView|always"
        android:title="@string/menu_search_label" />
* _SpannableStringBuilder.java_: `paramSpannableStringBuilder.append(paramString1).append(" ").append(paramString2);` can be replaced with `TextUtils.concat(paramSpannableStringBuilder, paramString1, " ", paramString2);` no difference in functionality, just improves code readability.
* avoid_progress_dialogs.png: Because it forces user to stare at the screen with no interaction.
    ![avoid_progress_dialogs](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/avoid_progress_dialogs.png)
* side-drawer.png: It is overwhelming and can have fewer items, items like "Lists" (require sign-in) and "Recent searches" (already visible in home screen) can be removed.
    ![side-drawer](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/side-drawer.png)
* User interaction with side-drawers is not high so they are a bit tricky, http://thenextweb.com/dd/2014/04/08/ux-designers-side-drawer-navigation-costing-half-user-engagement/
* wrong_overflow_menu_style.png: It is dark yet overall design feels like a Holo Light Theme.
    ![wrong_overflow_menu_style](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/wrong_overflow_menu_style.png)
* inconsistent_icons_style.png: Inconsistent icons style, official Android icons could have been sufficient here.
    ![inconsistent_icons_style](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/inconsistent_icons_style.png)
* Following http://source.android.com/source/code-style.html will improve code readability and maintainability. Some abstract classes for example currently in the codebase starts with Base and some do not, same for interfaces(starts with I), etc...
* com.booking.common.data: It is an interesting package 
* Adapt modern look and feel, Material Design, I did some simple skinning to some screens and in case there is a need to change something major A/B testing can be used to validate it.

    ![inconsistent_search_pattern](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/inconsistent_search_pattern.png)
    ![spacing_issue_1](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/spacing_issue_1.png)
    ![spacing_issue_2](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/spacing_issue_2.png)
    ![spacing_issue_3](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/spacing_issue_3.png)
    ![spacing_issue_4](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/spacing_issue_4.png)
    ![incorrect_text_identation_1](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/incorrect_text_identation_1.png)
    ![incorrect_text_identation_2](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/incorrect_text_identation_2.png)
    ![unnecessary_tabs](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Booking/unnecessary_tabs.png)
