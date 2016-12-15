# QueueR Engineering Notebook

# Alex Nguyen's Reflection Piece, Dec 14th 

Overall, I was very satisfied with this semester. I came into this class not knowing anything about mobile development. However, it was a field I was very interested in because it is still a new field that is evolving and because mobile apps are something I use and rely on every day. I was not aware about all the pros and cons about the industry, and felt like I learned so many things throughout this semester.

Technically, I learned various things. One thing that I improved on is Java, which I found very helpful. Prior to this, I was most proficient in C++ because it is the first object-oriented language that is taught in our introductory courses at Tufts. However, after the intro courses, it isn't really used again in other courses. As time went on, I forgot many things about C++, such as the syntax and its memory management, which was very harmful since I am now a senior looking for jobs after graduation. Not being proficient in an object-oriented language is very detrimental, since many technical questions asked in interviews revolve about object-oriented design. Therefore, getting more experience with using Java in this course was very useful, especially since you don't have to deal with memory management and pointers. The next thing I learned was basic Android development, which I found to be more enjoyable in web development. I really enjoyed how you could just drag widgets to a screen and alter the layout code to design the view. Whereas in web development, you have to continuously mess around with the HTML and CSS to get what you want. I also find using an object-oriented language to deal with an app's logic was more fun than having to use JavaScript. Finally, the last thing I learned was finding the correct APIs and libraries to achieve what I want. Firebase and ZXing turned out to be very easy to use, and are technologies I would strongly consider reusing in the future. 

Professionally, I also learned many things. The lightning talks from mobile developers from real companies were very informative and helpful. Most of the time in our courses, we usually only learn about what and how to code. We usually don't learn about how products get put into production, how companies deal with having to update their apps, how vital good feedback and ratings are in the success of an application, how teams in companies cooperate in order to achieve their goals. These are the few things I learned from just the lightning talks, and I felt like through them, I have a better understanding of how the tech industry works. 

Overall, I thought our instructor, Ming Chow, was very successful in his organization of the class. There were a few things I wish he could have done differently, however. One thing I would've liked to see are legs throughout the semester. Although he did have lectures about the different features of the Android system, it would have been nice to have the opportunity to implement those features. Because all our apps were different, we all did not necessarily have to use the same features. It would have been nice to have a few simple assignments to get us to become familiar with them and see if we want to use them in our apps. I also wished that we had the lightning talks earlier in the year. They were pretty informative and I learned things that I wish I knew earlier in the semester when we were designing our apps. 

If I had the opportunity to retake this class, I would probably try to schedule my time better. Because I was unfamiliar with mobile development, I underestimated how much time I needed to learn the new technology and apply it to our app. Similarly, I would also try to distribute my "work time" evenly between deadlines. I definitely did not do that well. Although we made some progress throughout the weeks, we should have done more work during those times. As a result, the amount of work piled on towards the deadlines.

Finally, if I could change only one thing about this mobile development course, I would definitely implement legs throughout the semester. As stated before, the Android system is very broad. I felt like there were many aspects about Android development that I did not use or even knew existed. Having small assignments through the semester to become exposed with these features would have been very useful and educational even if I don't end up using these features in my app. 

Overall, I am very proud with what I accomplished this semester and with my first mobile app that I put into production!

# Tommy Tianyu Zhu's Reflection Piece, Dec, 14th

+ What I learned technically

Technically I learned a lot during this course. The most important thing was proficiency in Java, which I had no prior experience of until this course. Secondly, I was familiarized with the Android platform's structure and basic techniques. And last, I learned a couple very useful APIs such as Zebra Crossing which allows you to scan QR codes and firebase which handles synchronous data storage and user authentication. 

+ What I learned professionally

I learned how important and useful git can be. I once messed up my code entirely and forgot what I did, but I quickly compared the versions and rolled back to the working code. It also enabled me to work my partner remotely. Alex and I have pretty different schedules and we don't meet up that often, but with git we can work individually and merge our works easily without losing track.

+ What I wish Ming could have done differently

I wish Ming could have added some simple labs at the beginning of the semester to help us better understand the Android platform and its development tools. I really appreciate the freedom and collaboration opportunity Ming granted us in this course, but a little hands-on knowledge and experiences before getting started would be really helpful. 

+ If I were to do this all over again, what I would do differently

I would start to work on each Leg much earlier than I did. One thing I learned is that things usually take a lot longer than I expected. I would also give more thoughts on the structure of the app before working on it. At first, I just assumed we would need a customer view that tells the customer their current position on the queue, very simple. However, it turned out to be much more complicated than I thought and took much longer to complete. 

+ If I could make one change to this Mobile Development course, what it would be

As an iPhone user, I wish the course could have been in iOS. I know the cost is greater for iOS development but I think Tufts has enough funding to support this one course maybe. Also I think most Tufts students have an iPhone, it would be nice to build an app that our friends can use on their devices. 

# Final:  Week of Dec 14th

We spent the last few weeks slowly working on the app to publish an [updated version](https://play.google.com/store/apps/details?id=com.alextommy.queuer) to the store. We used feedback that we've previously received from others to improve the app. 

We took some of this feedback into consideration when refining and implementing new features into our app. Here are the features we've implemented and the challenges we've faced: 

**Customer View**
Once scanned in, the customer can now see the name of the restaurant and their position in the queue. They can't scan a new QR code until they cancel their current request, which will then remove them from the queue. Instead of their position, we wanted an estimated time to be displayed. Therefore, the restaurant host would be able to input their estimate for the customer into the app and it would be displayed in this view. However, due to time constraints, weren['t able to implement this feature. Although showing the customer's position is a great alternative, it has its flaws. For example, just because a customer is the first to sign up, it doesn't necessarily mean that they will be seated next. A party of 2 is easier to seat than a party of 20 who is ahead of them. Overall, implementing this view was simple. We just needed to compare the user's check-in time with others who are still waiting in order to calculate the position.

**Push Notifications**
The user will now be sent a notification when they are the next to be seated, regardless of whether they are in the app or not. We felt that this was a feature that was necessary, since users are probably not going to keep our app open just to see changes in their position. Like the other features, Firebase made implementing this very simple with their integrated push notification system. 

**User Experience Changes**
We removed ability to delete restaurant account; we thought that this was unnecessary. Restaurants can also now delete entries in the queue.

**UI Improvements**
Although we received many compliments about our UI, we still thought it needed improvements. Once change we made was that we changed the accent color from yellow to white. Also, in the restaurant view, we changed the buttons into a navigation bar. This makes the view look much more cleaner and allows more of the queue to be shown at once. We also fixed the bug in the restaurant creation screen where the restaurant input was being shown as a password. 

**Bug Fixes**
We removed the unintentional toasts that were shown when a user tried to make an account. We also fixed a bug where the app crashed when the restaurant tries to edit an entry added through QR code scan.

**Features We Still Want to Implement**
+ Due to time constraints, we did not fix the bug where a confirmation email was not being sent when the user made an account. However, we thought that this wasn't exactly necessary, so we removed the notification that an email was being sent.
+ As stated before, we weren't able to implement the estimated seating time for the customer view. However, we feel like this feature is necessary and plan on implementing it in the future.
+ Geolocation. Previously, we wanted to add geolocation so that people couldn't mess with the restaurant and make fake entries into the queue, or they can't just suddenly change their mind and leave the restaurant without notifying the host. The user would have to be within a certain radius in order to add themselves and remain on the wait list. However, we knew that this was a lot of work and did not make this feature a priority. If we have more time in the future, it is something we plan on adding.

Overall, regardless of the features we were unable to add, we are very proud of the outcome of our app.

# Week of Nov 20th

This week, we did not make any updates to our app. However, we started marketing our app and we received feedback on how our app can be approved: 

**Marketing**
We've simply been sharing the link to our app through social media and word of mouth. However, if we were capable, we would definitely try out larger methods of advertising our app. We feel like advertisement is essential for the success for our app since the audience for our app is very small. This app would only be used by restaurants who have queues that are hard to manage and handle. Therefore, if we can get those restaurants to use this app, they can spread the word to their customers. 

**Feedback**
+ The UI, logos, and icon were very aesthetically pleasing!
+ Some people were confused on what the purpose of the app was. 
+ Few bugs were found, such as toasts with code being shown to the user and when signing up, the restaurant text field was in a password view. 
+ People were not receiving confirmation emails after signing up.
+ Have an alternative way to get put into the queue besides scanning the QR code, like entering a character string.

# Week of Nov 13th

This week, we finally wrapped up the all the necessities for our app and published it to the [Google Play store](https://play.google.com/store/apps/details?id=com.alextommy.queuer)! Here are the features that we've implemented and the challenges that we faced:

**Restaurant Authentication**
Restaurant owners now have to sign up for an account to be able to see their own personal queues and get their unique QR code. This was implemented via Firebase. It was very easy to implement and well documented. Creating users was just a matter of retrieving the values that was inputted and putting it into a function that gets sent to our Firebase developer consoles. Firebase also provides easy account management with simple functions for things like email and password changes. The most surprising part was that it even emails the users for us! Would definitely consider using Firebase again in the future for user authentication. 

**Restaurant Database**
After a few weeks, we have finally implemented the Firebase database to store the restauraunt's queue and its entries. In our database, for each restaurant, we store the name of the restaurant and a list of entries, which are just the Customer objects that we've written in our code. Like authentication, the Firebase was also very easy to implement. However, the documentation was a bit confusing. In the code, you have a reference a certain section of the database and a listener that is attached to it that returns the data whenever the database is altered. Therefore, in the beginning, we were very confused because we wanted to get the data whenever the activity was begun. However, when you first open up an activity, the data isn't be altered so we thought we couldn't access it. We tried to find workarounds to this. For example, Firebase has a function where you can access the database once without having to change the database. We soon realized that the listener also gets triggered when an activity is started even though no changes were made. Besides that, manipulating that database was very easy. Firebase provides simple functions to allow us to do so. In future projects, we would also consider using Firebase database again due to its ease. However, it really depends on the type of project, because in comparison to SQL databases, Firebase lacks the functionality of querying and searching the database. For example, it would have been nice to query the database and get the data back sorted already, but we had to sort it ourselves. 

**QR Codes and Scanning**
As stated before, we used the ZXing library in order to implement all the features related to the QR codes. We already had the scanning implemented, but before, we did not have authentication set up. Therefore, all scans, regardless of the code, were added to an arbitrary restaurant list. Now that we have authentication, we were able to generate unique QR codes for each restaurant user. When restaurant owners sign up, they get added to the database with a unique key. That key is then used by the ZXing library to generate the restaurant's QR code. Therefore, when users scan a restaurant's QR code, their client will retrieve that restaurant's database key and use that key to add the user to the waitlist. We did not have much trouble using the ZXing library. 

**Things We Want to Implement in the Future**
Due to time constraints, we did not have time to implement everything that we wanted in our first production release. One of these features is a **customer view**. Currently, when a user scans themselves into the queue, they simply get sent back to the title screen with a toast notifying them that they were added. In the future, we want to have a customer view after scanning where the user can see the restaurant name and an estimated time to get seated that is provided by the restaurant owners. This way, they have something to refer to while they are waiting. We also want to implement **push notifications**. When the table is ready for the user, they will receive a notification on their phones, regardless if they are in the app or not. Finally, the last thing we would want to possibly implement is **geolocation**. We realized that some users may mess with the restaurant and save their QR code to enter themselves into the list even though they're not actually looking to eat. One way we thought to prevent this is to add geolocation, so that the customer cannot add themselves to the list and remain in it unless they are within a certain radius to the restaurant. However, this is a lot of work. We'd have to implement the Google Maps API and modify the database to hold restaurant locations. This is something we would only implement if we happen to have enough time. However, considering our schedules, it is not one of our priority features to add.

# Week of Nov 6th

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

# Testing Our App, Week of Nov 1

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

# Week of Oct 28th

This week, we have begun setting up the database. Instead of using PostgreSQL like we originally planned, we decided to use a Firebase database instead, which is NoSQL. We realized that a relational database isn't necessary for our app. This will save us time because we won't have to set up an API. Also, Firebase is incredibly easy to set up and connect to our app. 

We also have begun inspecting our code with Lint. As seen below, there are some errors from our code. MANY of these errors come from spelling, which will likely be ignored. We are currently in the progress of fixing these errors.

<img src = "http://i.imgur.com/JTAAjoQ.png" title = "lint"></img>

Next steps: We will test our app with Fabric's crashlytics and Veracode Analysis Center. We will also continue to connect our app to the database. We will also continue to work on adding colors to our app (explained in the Week 4 blog entry). 

# Week of Oct 21st

This week we continue the implementation of the QR scanner. We are still in the progress of adding colors to the list (explained in the previous blog entry). 

We still have not set up the database and are planning to have it done by next week. 

We will also begin testing our application by using Lint, Fabric's crashlytics, and Veracode Analysis Center.

# Week of Oct 15th

This week, we implemented the QR scanner into the app. The app now has a title page where the user can switch between the customer view and the restaurant view using buttons. When the customer view is clicked on, it opens up the QR code scanner (implemented using the ZXing library). Once the code is scanned, a window is popped up allowing the customer to enter their details, which is then entered to the restaurant's waitlist. When the restaurant button is clicked on, it brings the user to the waitlist. 

There were a couple of problems we encountered: 

(1) Neither of us had Android phones, so we tried to make the emulator use the webcam on our computers. However, we ran into a dead end and wasted a lot of time. We ended up having to find a physical device to test our app.
(2) We weren't able to maintain the data within the waitlist when switching between activities. To do so, we would have to use parceable, which seems to take a long time to implement. We decided not to use it because we will be implementing our database soon. Instead of passing on data via parceables, we can just fetch data from the database instead. 

Next steps: 
We will try to set up a database and an API to go along with it so that we can manipulate the database from the app. 

# Week 3 of Oct 8th

We've added an onItemClickListener so that we can edit the list content when we click on it. 

Here's our functionality TODO list:

1. Add the QR code scanning functionality to the app so that customers can scan a QR code and it would bring them to a view where they can enter their data and be added to the waitlist. To do so, we plan on using ZXing (https://github.com/zxing/zxing) which is a library that helps with processing images, such as QR codes or bar codes. 

2. Make each entry/row have a different colored background depending on the customer's waiting status. If they have checked in but haven't been given a estimated time, then it would be red. If they have been given a time but haven't been seated, then it would be orange. If they have been seated, then it would be green.

3. Sort the list by check-in time and status (described above). Red entries would be at the top, while green entries would be at the bottom.

4. Have a title page where we switch between customer view and restaurant view. The customer button would open the camera so that they can scan the code. The restaurant button would lead to the waitlist. 

We plan to postpone setting up the database. For our MVP, we will just have the entries be added locally. 


# Week of Sept 29th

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