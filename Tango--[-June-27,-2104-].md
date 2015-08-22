Some notes on how to improve Tango for Android, experience and performance:
----
1. FloatingChatHeads:
    * Use `Scroller` or [**`OverScroller`**](http://developer.android.com/reference/android/widget/OverScroller.html) to handle the ChatHead movement _onFling_ instead of _SlideAnimation_. 
    * _FlingMessageView.java_, _FlingGestureListener_ : _onFling_ method calls _startFlingAnimation_ which is supposed to do the actual movement but it is done via Animation, _SlideAnimation_. 
    * Using Animation will result in a very smooth motion effect, In [HoverChat](https://play.google.com/store/apps/details?id=com.ninja.sms.promo) we used _OverScroller_, and [Facebook Messenger](https://play.google.com/store/apps/details?id=com.facebook.orca) also uses it. _OverScroller_ is tricky though because it uses two separate unrelated _SplineOverScroller_ _mScrollerX_, _mScrollerY_.
    * Having a reference to the _FloatingMessageService_ in _FloatingChatHeadsAdapter_ and _FloatingMessageListAdapter_ does not sound like a very good idea, it would not cause memory leak but still.
    * _FLoatingMessageService_ is not closed when user closes all _FloatingMessages_.

2. AndroidManifest.xml:
    * Target latest Android sdk android:targetSdkVersion="19" in uses-sdk tag to avoid menu button of shame plus using an actual ActionBar.
    
        ![tango_actionbar](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Tango/side_by_side.png)

3. tutorial_view_pager_activity.xml, tutorial_view_pager_activity.png:
    * Use _FrameLayout_ instead of _RelativeLayout_, _FrameLayout_ is lighter and it will do the job.
    * Swapping _CirclePageIndicator_ color values _app:fillColor="#ffcf3919"_ _app:pageColor="#ffff927a"_ makes more sense because that would give the active page a more highlighted color.
    * Update _android:paddingBottom="14.0dip"_ for _tutorial_indicator_skip_ button to be like _paddingTop_ because it is now off by two pixels and let the view calculate its correct height instead of fixing it to 50.0dip because so it would work with any font size.

        ![tutorial_view_pager_activity](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Tango/tutorial_view_pager_activity.png)

4. Confusing use of tabs in confusing_tabs.png

    ![confusing_tabs](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Tango/confusing_tabs.png)

5. Using Android default preferences with custom preference widgets instead of layouts and normal Activity would insure the correct spacing and feel on different screens, check settings.png

    ![settings](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Tango/settings.png)

6. profile_settings_x.png could be improved by simply using _EditText_ _hint_ instead of labels (_TextView_) and dialogs and unify fields size and surrounding space.

    ![profile_settings_1](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Tango/profile_settings_1.png)
    ![profile_settings_2](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Tango/profile_settings_2.png)
    ![profile_settings_3](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Tango/profile_settings_3.png)

7. Obfuscation should be the way to go, check [src_tree.pdf](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Tango/src_tree.pdf). Plus it would help decrease the app size by 1 MB or even slightly more, dex file should be smaller after obfuscation.