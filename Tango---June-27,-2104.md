Some note on how to improve Tango experience and performance:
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
