# Android Notification and Calendar API
This application was an exercise to use Android's CalendarView and Calendar utility. The goal was to have an application that creates an event, as well as can update the date on screen.

# Summary
1. Calendar View

This view allows the user to select a date, and add an event on that date. The date selected is not only displayed in the CalendarView of the Activity, but also in a TextView above the Calendar that enables the user to confirm that the date has been selected.

2. Event View

The next view opens Google Calendar, and pulls data from the Intent that populates fields within the Calendar App that was passed via the putExtra() methods in the Intent.

# Details
This application was very simple, and was quite easy to build. The only difficult part that I had trouble with was enabling the app to pull data from the Calendar's selected date, and pushing that through the button to the Google Calendar Intent.

# Video
Below is a video that contains an explanation of how the code works, and an example run of the application.

[Find the video here.](https://www.youtube.com/watch?v=Tsjo7F4n8_c)


# Screenshots
Below is the source code that I created.

![](https://github.com/c-swa/web-and-mobile-programming/blob/main/ICP-14/Documentation/onCreate.png)
The first Screenshot is that of the `onCreate()` method. It contains most of the setup and the `listeners` for the application.

![](https://github.com/c-swa/web-and-mobile-programming/blob/main/ICP-14/Documentation/createEvent.png)
The second screenshot is of the `createEvent()` method, where when the button is pressed, it will pull the data from the calendar. 

![](https://github.com/c-swa/web-and-mobile-programming/blob/main/ICP-14/Documentation/linearLayout.png)
The third screenshot is of the XML of the UI, where the design of the application is setup.