# QueueR Engineering Notebook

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