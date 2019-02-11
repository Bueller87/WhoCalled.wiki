# User Story
As a user, I can see all the call logs (incoming and outgoing) on my phone.

***

## Requirements
1. Up to 50 call log items are displayed
2. Phone number, Call direction (incoming, outgoing) and time-stamp are displayed in a list

***

## Extra Credit
Updates right after the phone call ends without pull-to-refresh

***

## Q&A
**Q1:** What are the libraries or frameworks you have chosen? and why?<br>
**A1:** Android ViewModel, LiveData, Fragments, Broadcast Receiver,  Butterknife.

**Q2:** If you had more time, what would you have done better?
**A2:** I tested the permissions and call management for API levels (19,24,27,28), and found several inconsistencies that led to bugs. So there are probably more issues on different Android builds that I didn't have time to test.


**Q3:** What are some of the key architecture considerations?

**A3:** My overall approach was to implement a clean, extendable and testable example. We all have built prototypes that become the product before. With this in mind I chose an extensible MVVM design pattern using the Android Architecture Components.

