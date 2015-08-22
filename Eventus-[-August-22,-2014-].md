Some notes on how to improve Eventus for Android, experience and performance:
----
1. Constructing keys at runtime from pieces or use bit manipulation (like XOR with some other string) to hide the actual keys would be safer. Currently you have keys in _strings.xml_, _airshipconfig.properties_, _LinkTwitterActivity.java_ and _TrackedActivity.java_ files:
    * _map_key_: you don't want to make it easy for others to use your quota of daily responses, if I remember correctly some APIs like places had limits.
    * _applicationId_: com.facebook.sdk.ApplicationId
    * _gcmSender_
    * _ga_trackingId_

2. Back stack issues:
    * After login, _LoginActivity_ should have been removed from the stack, so when when backPressed while in _MainActivity_ app would close
    
3. Custom Typefaces can be loaded in static variables once to avoid loading them in each activity and adapter _getView_ calls:
    * `Typeface typeface = Typeface.createFromAsset(getAssets(), "fontawesome-webfont.ttf");`

4. too_much_actions.png
    * Colors are a bit overwhelming and can district user from the main action _"Join the folks"_ 
    * _"Join the folks"_ scrolls up and down, having it in a static position like in ActionBar, sticked to the bottom of the screen, etc... could drive more traction

        ![too_much_actions](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/too_much_actions.png)

5. different_transition_animation.png
    * Activity transition animation is inconsistent. When Community header is clicked it opens a new activity from right while clicking content fade-in the new activity

        ![different_transition_animation](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/different_transition_animation.png)

6. hard_to_understand_actions.png
    * There is an actual need for the SatelliteMenu:
        * It is hard to understand what action does what
        * Its animation is not that smooth
        * Incorporating these action within the main UI itself should increase user interaction with these actions
        * It does not feel original, a Path widget
    * Edit, Timeline related action, maybe it should be "Add" instead
    * Poll, seems like a Timeline related action too
    * Share, can be moved to the ActionBar
    * e-mail, can be moved under date and address, contact organizer
    * Location, I think the map beside the event date and address is enough

        ![hard_to_understand_actions](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/hard_to_understand_actions.png)

7. not_so_android_search_box.png
    * This search UI pattern is more iOS than Android. Android users would be instead familiar with search box in the ActionBar itself or as an icon in it

        ![not_so_android_search_box](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/not_so_android_search_box.png)

8. improved_typography.png
    * I made some subtle changes which makes text more readable in my opinion

        ![improved_typography](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/improved_typography.png)

9. not_so_android_tabs_1.png, not_so_android_tabs_2.png and not_so_android_tabs_3.png
    * Tabs do not feel like Holo/Material Android tabs. they break the design language a bit

        ![not_so_android_tabs_1](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/not_so_android_tabs_1.png)
        ![not_so_android_tabs_2](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/not_so_android_tabs_2.png)
        ![not_so_android_tabs_3](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/not_so_android_tabs_3.png)

10. pager_issue.png
    * Pager indicator indicates there are more than one page even though there is only one available page

        ![pager_issue](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/pager_issue.png)

11. spacing_issue_1.png, spacing_issue_2.png, spacing_issue_3.png and spacing_issue_4.png
    * Spacing is inconsistent and does not feel right. Following Holo/material design guidelines would make these screen more easy on the eye. http://developer.android.com/design/style/metrics-grids.html, http://www.google.com/design/spec/layout/metrics-and-keylines.html#metrics-and-keylines-keylines-and-spacing

        ![spacing_issue_1](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/spacing_issue_1.png)
        ![spacing_issue_2](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/spacing_issue_2.png)
        ![spacing_issue_3](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/spacing_issue_3.png)
        ![spacing_issue_4](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/spacing_issue_4.png)

12. tutorial_action_focus_issue.png
    * The image used in the tutorial can distract user from the actual action which is _"Get Started"_

        ![tutorial_action_focus_issue](https://dl.dropboxusercontent.com/u/31123652/apps_stripped/Eventus/tutorial_action_focus_issue.png)

13. GeneralSearchActivity.java
    * _searchable.xml_ and _searchable_ _meta-data_ will a more consisting search experience across the app http://developer.android.com/guide/topics/search/search-dialog.html

14. AddFriendActivity.java, AddPollActivity.java, AddPostActivity.java, AgendaUsingTabStrip.java, AttendeesListActivity.java, CheckInActivity.java, CitiesActivity.java, EditProfileActivity.java, EventDetailsActivityNew.java, FeedsFollowUsers.java, GeneralSearchActivity.java, InterestsActivity.java, ...
    * Avoid inline resources:
        * `setTextColor(Color.parseColor("#aaaaaa"))`
        * `getSupportActionBar().setTitle("Create poll")`
        * `setHint("Answer # " + ...)`
        * `getSupportActionBar().setTitle("Create post")`

15. Maybe add more checks to http://eventtus.com/user/forgot-password/request because this page can expose usernames registered in the system

16. I think http://viewpagerindicator.com/ is better and more widely used than https://github.com/pakerfeldt/android-viewflow. It appears that you are already using that is why I was not sure why would you use ViewFlow too.

