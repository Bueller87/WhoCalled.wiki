# User Story
As a user, I can see all the call logs (incoming and outgoing) on my phone.

## Requirements
- [x] Up to 50 call log item should be displayed
- [x] Following information should be displayed in each cell - Phone number, Call direction (incoming, outgoing) and time-stamp Phone number, Call direction (incoming, outgoing) and time-stamp are displayed in a list

## Extra Credit
- [x] Refresh - Using pull-to-refresh. (**Bonus point: Update right after the phone call ends without pull-to-refresh**)

## Checklist
- [x] Is the app responsive?
- [x] Is the code modular?
- [x] Is the code following all the best practices?
- [x] Have you run a lint tool?

## Screenshot
<img src="https://github.com/Bueller87/WhoCalled/blob/master/screenshots/Screenshot_1.png" width="25%" height="25%" >

***

## Resources
*   [Request App Permissions](https://developer.android.com/training/permissions/requesting) 
*   [List Material Design - Two Line](https://material.io/design/components/lists.html#theming) 
*   [Is the phone ringing?](http://gabesechansoftware.com/is-the-phone-ringing/#more-8) 

## Libraries
*   [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)
*   [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
*   [DataBinding](https://developer.android.com/topic/libraries/data-binding/)
*   [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver)
*   [Butterknife](https://github.com/JakeWharton/butterknife) Bind Android views and callbacks to fields and methods. 
*   [Espresso](https://developer.android.com/training/testing/espresso/) Use Espresso to write concise, beautiful, and reliable Android UI tests.

## Q&A
**Q1:** What are the libraries or frameworks you have chosen? and why?<br>
**A1:** MVVM with Data Binding on Android has the benefits of easier testing and modularity, while also reducing the amount of glue code that we have to write to connect the view + model.

**Q2:** If you had more time, what would you have done better?<br>
**A2:** I tested the permissions and call management (Broadcast Receiver) for API levels (19,24,27,28), and found several inconsistencies that led to bugs. So there are probably more issues on different Android builds that I didn't have time to test.
Also add:
* Dependency Injection (Dagger 2)
* [Implement navigation with the Navigation components](https://developer.android.com/topic/libraries/architecture/navigation/navigation-implementing)
* Unit and UI tests using JUnit and Espresso.
* Content provider queries (Contacts, Call Log) should be called off the main thread. 
* Grouping calls with same number and date into one item. Just like the algorithm Brenton and I worked on during our phone interview.


**Q3:** What are some of the key architecture considerations?<br>
**A3:** My overall approach was to implement a clean, extendable, maintainable and testable example. We all have built small proof of concept prototypes only for that code to become the product's code base. With this in mind I chose an extensible MVVM design pattern using the Android Architecture Components. We can therefore easily extend this app to resemble the Hiya app's functionality by adding a ViewPager or TabLayout to the main activity. Then creating fragments (LookupFragment, BlockListFragment etc) for a modular "plug-in" type design. Each fragment blissfully unaware of the next.  

