# QueueR Engineering Notebook

# Tommy Tianyu Zhu's Reflection Piece, Dec, 14th

+ What I learned technically</br>
Technically I learned a lot during this course. The most important thing was proficiency in Java, which I had no prior experience of until this course. Secondly, I was familiarized with the Android platform's structure and basic techniques. And last, I learned a couple very useful APIs such as Zebra Crossing which allows you to scan QR codes and firebase which handles synchronous data storage and user authentication. 

+ What I learned professionally</br>
I learned how important and useful git can be. I once messed up my code entirely and forgot what I did, but I quickly compared the versions and rolled back to the working code. It also enabled me to work my partner remotely. Alex and I have pretty different schedules and we don't meet up that often, but with git we can work individually and merge our works easily without losing track.

+ What I wish Ming could have done differently</br>
I wish Ming could have added some simple labs at the beginning of the semester to help us better understand the Android platform and its development tools. I really appreciate the freedom and collaboration opportunity Ming granted us in this course, but a little hands-on knowledge and experiences before getting started would be really helpful. 

+ If I were to do this all over again, what I would do differently</br>
I would start to work on each Leg much earlier than I did. One thing I learned is that things usually take a lot longer than I expected. I would also give more thoughts on the structure of the app before working on it. At first, I just assumed we would need a customer view that tells the customer their current position on the queue, very simple. However, it turned out to be much more complicated than I thought and took much longer to complete. 

+ If I could make one change to this Mobile Development course, what it would be</br>
As an iPhone user, I wish the course could have been in iOS. I know the cost is greater for iOS development but I think Tufts has enough funding to support this one course maybe. Also I think most Tufts students have an iPhone, it would be nice to build an app that our friends can use on their devices. 

# Final Week, Dec, 14th

This week we updated our app with new features, bug fixes, and better UI. The details are bellow:

+ Added a customer view. Once scanned in, the customer can now see the name of the restaurant and their position in the queue. They can't scan a new QR code until they log off from the current restaurant, which will then remove them from the queue
+ The customer will now get push notifications when they are next in the queue or removed from the queue
+ Improved UI design, changed accent colors to white
+ Changed buttons in restaurant view to a navigation bar
+ Removed unintentional toasts
+ Removed ability to delete restaurant account
+ Restaurants can now delete entries in the queue
+ Fixed a bug where the app crashes when the restaurant tries to edit an entry added through QR code scan

# Week 8, Nov, 13th

We finished the app's basic features and put it on the google play store this week. The app now allows the restaurant to register via email/password and creates a queue list in our database for each restaurant. The app automatically generates a QR code for each restaurant that they can save in their phone's gallery. Customers can add themselves to a restaurant's queue list by scanning the restaurant's unique QR code. Restaurants can manage the list after signing into the app. 

# Week 7, Nov, 6th

This week Tommy had an event at Harvard so the progress was halted. We ran into a problem where the same code would crash Tommy's android emulator but works perfectly on Alex's. We haven't been able to figure out the problem because the testing methods we mentioned earlier in the log don't register this as a crash since it crashes the emulator itself instead of the app.

update: Tommy's crash was fixed after rebooting the laptop and using a 64 bits emulator instead of 32 bits. 

Features to be added: 
- Get scanner to recognize code
- Setup database
- Add statuses to the entry list. Statuses: "not given an estimated time", "given an estimated time", "seated" and organize list by status + time
- Insert "check-in time"
- Remove "wait time" from sign-in popup
- Create a signup for restaurants and generate a unique QR code for each of them
- Associate each QR code with a different sign in popup for each restaurant
- Create a waiting screen for the user after they signed in. Should display restaurant name and estimated wait time after the restaurant response.

# Testing Our App - 11/1/2016

<b>Lint</b>
The first tool we used to test our app was Lint, which identifies problems with the quality and structure of given code. It was incredibly easy to use in Android Studio; all we had to do was press a button. It would have been helpful to learn about this tool early on so that the problems identified with Lint just don't pile on. The before and after lint reports can be found in our tests directory. Although we solved most of the problems, there were some that we chose to ignore. Normally, you would put these issues inside a lint.xml file for Lint to ignore, but we could not get it to work even though we put this file in the correct directory as stated in the Lint documents. These issues that we chose to ignore are explained below: 

<i>Gradle Dynamic Version: Avoid using + in version numbers; can lead to unpredictable and unrepeatable builds (io.fabric.tools:gradle:1.+)</i>
This was how we were instructed to use the Fabric tool, so we're choosing to ignore this. 

<i>Obsolete Gradle Dependency: Old buildToolsVersion 24.0.1; recommended version is 24.0.3 or later</i> 
An updated version isn't necessary for our app to be running + it's annoying to update every time it updates. 

<i>Overdraw: Painting regions more than once: Possible overdraw: Root element paints background @color/white with a theme that also paints a background (inferred theme is @style/AppTheme_NoActionBar)</i> 
This problem resolves around manually making the backgrounds of our popup windows white. We were having difficulty trying to find a workaround around this. We will temporarily keep our original code for this since Lint marks this as a performance problem and popup windows are only occasionally opened. Therefore, the performance shouldn't suffer that much.

<i>Missing support for Firebase App Indexing: App is not indexable by Google Search; consider adding at least one Activity with an ACTION-VIEW intent filter. See issue explanation for more details.</i>
We do not need our app to be app to be Google-searchable. Maybe in the future. 

<i>Declaration redundancy: Can be package local</i>
Unclear on how to fix this. This problem stems from having our Java classes from being public. This does not seem to be a critical problem, so we're ignoring it for now.

<i>Unused Method Parameters</i>
This problem stems from putting View in our onclick functions, which is a requirement for Android. Therefore, we're ignoring this problem.

<i>Internalization issues: File was loaded in the wrong encoding: 'UTF-8'</i>
This problem stems from wrong encoding in log files. Therefore, we're ignoring this problem since it doesn't affect our app performance.

<i>Properties Files: Unused Property</i>
This problem stems from a file containing our API key that Fabric requires us to have for Crashlytics. Because it is not something we coded ourselves, we're ignoring this problem.

<i>Spelling</i>
We're getting spelling errors from log files and files that we did not write. Therefore, we're ignoring this problem.

<b>Veracode</b>
Veracode is another testing tool that tests the security of given apps. All we had to do was provide our APK and it gave us a thorough report of flaws and vulnerabilities within our code. However, it took some time to get this report (approximately an hour). It's not the best tool if you're looking for results instantaneously. However, given the amount of detail that the report provides, an hour of wait time is reasonable. 

The report can be seen in our tests folder. According to the tool, we only have medium and low-leveled flaws, all of which come from tools/libraries we are using (ZXing/Fabric), so there was nothing that we had to fix. 

<b>Fabric/Crashlytics</b>
Fabric's Crashlytics function is a neat tool for us to record and track the crashes of our app. It is simple to use and easy to manage. The only thing we needed to do was installing the Fabric plugin in the Android Studio, and then it would automatically add a few lines of codes to our app that enables Crashlytics to track our crashes. It can pinpoint the exact line of code where the app crashed, which is very useful when debugging. We can then access the Crashlytics reports both in Android Studio and on the Fabric website. All team members have access to the reports. 

Because our app is still in an early stage with few functionalities, we did not experience any crashes, so there isn't a crash report available. However, it will come in handy in the future app building process.

<b>Usability Testing</b>
We let some of our friends check out our app and asked for their feedback. Most of them thought our app idea is solid. They did not run into any bugs or crashes when using the app. Some of them believed that our UI needs to have a better design, which we agree. We will work on changing the UI when we finish most of the coding.

# Week 6, Oct 28th

This week, we have begun setting up the database. Instead of using PostgreSQL like we originally planned, we decided to use a Firebase database instead, which is SQL. We realized that a relational database isn't necessary for our app. This will save us time because we won't have to set up an API. Also, Firebase is incredibly easy to set up and connect to our app. 

We also have begun inspecting our code with Lint. As seen below, there are some errors from our code. MANY of these errors come from spelling, which will likely be ignored. We are currently in the progress of fixing these errors.

<img src = "http://i.imgur.com/JTAAjoQ.png" title = "lint"></img>

Next steps: We will test our app with Fabric's crashlytics and Veracode Analysis Center. We will also continue to connect our app to the database. We will also continue to work on adding colors to our app (explained in the Week 4 blog entry). 

# Week 5, Oct 21st

This week we continue the implementation of the QR scanner. We are still in the progress of adding colors to the list (explained in the previous blog entry). 

We still have not set up the database and are planning to have it done by next week. 

We will also begin testing our application by using Lint, Fabric's crashlytics, and Veracode Analysis Center.

# Week 4, Oct 15th

This week, we implemented the QR scanner into the app. The app now has a title page where the user can switch between the customer view and the restaurant view using buttons. When the customer view is clicked on, it opens up the QR code scanner (implemented using the ZXing library). Once the code is scanned, a window is popped up allowing the customer to enter their details, which is then entered to the restaurant's waitlist. When the restaurant button is clicked on, it brings the user to the waitlist. 

There were a couple of problems we encountered: 

(1) Neither of us had Android phones, so we tried to make the emulator use the webcam on our computers. However, we ran into a dead end and wasted a lot of time. We ended up having to find a physical device to test our app.
(2) We weren't able to maintain the data within the waitlist when switching between activities. To do so, we would have to use parceable, which seems to take a long time to implement. We decided not to use it because we will be implementing our database soon. Instead of passing on data via parceables, we can just fetch data from the database instead. 

Next steps: 
We will try to set up a database and an API to go along with it so that we can manipulate the database from the app. 

# Week 3, Oct 8th

We've added an onItemClickListener so that we can edit the list content when we click on it. 

Here's our functionality TODO list:

1. Add the QR code scanning functionality to the app so that customers can scan a QR code and it would bring them to a view where they can enter their data and be added to the waitlist. To do so, we plan on using ZXing (https://github.com/zxing/zxing) which is a library that helps with processing images, such as QR codes or bar codes. 

2. Make each entry/row have a different colored background depending on the customer's waiting status. If they have checked in but haven't been given a estimated time, then it would be red. If they have been given a time but haven't been seated, then it would be orange. If they have been seated, then it would be green.

3. Sort the list by check-in time and status (described above). Red entries would be at the top, while green entries would be at the bottom.

4. Have a title page where we switch between customer view and restaurant view. The customer button would open the camera so that they can scan the code. The restaurant button would lead to the waitlist. 

We plan to postpone setting up the database. For our MVP, we will just have the entries be added locally. 


# Week 2, Sept 29th

This week we started to build the app. We chose the 1st app idea because for the 2nd app it's hard to associate each of the dishes with a unique QR code, and there aren't many opportunities to expand on new ideas. For our app build, right now it has a listview that holds customer information (name, party size and wait time), and 3 textviews that are the titles of the list. There is an "add entry" button at the buttom of the screen that when clicked on will show a pop up window where you can enter information for a new customer and add it to the listview. Next we plan to make the list editable by tapping on list items, and set up a database that holds the entry information. 

# Week 1

<b>Description</b> <br>
There are two applications that we are currently considering: (1) a queueing system for restaurants and  (2) a calorie counter for the dining halls. 

(1) This application is a queueing/waitlist + reservation + ordering system for restaurants. During busy hours, such as lunch or dinner time, it gets hectic in restaurants. People may be waiting in the restaurant while not being approached by the host for a while. A solution to this is to allow the  customers to do this themselves. Customers could scan a QR code and list the number of people in their party to automatically add themselves on the waitlist. While they are waiting, they could also look at the menu and order their food. When they have time, the restaurant could use their interface to notify their customers about the wait time. 

(2) This application is a calorie counter for Tufts dining halls. When going to the dining halls, it is difficult to track the calories and nutrients of each food, especially during peak hours when you feel rushed to get your food to get the line moving. This app tries to solve this problem by using the camera to quickly scan QR code on the labels of each respective food to obtain and quickly tabulate the calories and nutrients of your meal. 

<b>Who would use our apps?</b><br>
(1) The stakeholders are the restaurant owners, and the customers are the restaurant customers. 

(2) The customers of this app are primarily Tufts students and faculties. The stakeholders are Tufts dining halls and cafe. 

<b>Basic View of the App</b><br>
(1) <a href="http://imgur.com/t2FKYGT"><img src="http://i.imgur.com/t2FKYGT.png" title="queue" /></a>

(2) <a href="http://imgur.com/N4xQw02"><img src="http://i.imgur.com/N4xQw02.png" title="calorie" /></a>

<b>Architecture of our app</b><br>
<a href="http://imgur.com/AxZEbDT"><img src="http://i.imgur.com/AxZEbDT.png" title="architecture" /></a>

<b>Core functionalities of our app</b><br>
(1) The core functionalities are scanning QR codes, reservation and queue databases. 

(2) Scanning QR codes, calculate calories. 

<b>Secondary functionalities</b><br>
(1) Money transaction API, so people can order and pay for their food while waiting, and the chefs can get a headstart.

(2) Recommend food based on user profile and goals. 

<b>Mobile device features that we might use</b><br>
(1) This app will use the camera in order to scan QR codes. It may also use SMS to notify the user about wait times or when their table is ready 

(2) This app will primarily use just the camera. 

<b>Possible Limitations?</b><br>
(1) One limitation is the money transaction aspect of the app. We do not have any restaurants cooperating with us, and it would be difficult to test ordering food. 

(2) We have to let Tufts Dining give us their database and convert it to fit our system. As an alternative, we plan to scrape the menu online in order to get the data. Also, the food recommendation algorithm could be complicated. 


<b>How we plan to advertise the app.</b><br>
(1) We could manually notify restaurant owners and try to convince them to try the app. We could also try to find a popular newsletter for restaurant owners or food lovers and try to advertise it there. 

(2) This app would be advertised through the dining halls, flyers throughout campus, or school newsletters. 