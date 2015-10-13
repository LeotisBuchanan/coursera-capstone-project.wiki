####  Application architecture diagram

![architecture diagram](https://rawgit.com/LeotisBuchanan/coursera-capstone-project/master/architecture.svg)


### Main User Interface mocks

#### Check-in activity user interface

 <img src="https://cdn.rawgit.com/LeotisBuchanan/coursera-capstone-project/master/checkin.png" alt="Smiley face" height="300" width="200"> 


#### Feedback activity user interface

 <img src="https://raw.githubusercontent.com/LeotisBuchanan/coursera-capstone-project/master/feedback.png" alt="Feedback activity user interface" height="300" width="200"> 


#### Registration activity user interface

 <img src="https://raw.githubusercontent.com/LeotisBuchanan/coursera-capstone-project/master/register.png" alt="Feedback activity user interface" height="300" width="200"> 


#### User Login activity user interface

<img src="https://raw.githubusercontent.com/LeotisBuchanan/coursera-capstone-project/master/login.png" alt="Feedback activity user interface" height="300" width="200"> 


### Implementation Considerations

#### What will the user interface look like for a Teen so it is quick and simple to use? What input and output information will the (at least) three different user interface screens provide?
1. See the mock user interfaces

#### How will Reminders be delivered to a Teen in a way that will help the Teen to use the app more frequently and consistently?

1. As shown in application architecture diagram, the app will generate notifications at intervals. When the user clicks the notification the app will display the checkin screen. 

#### What Questions will the Teens be asked? 
The teen will be asked the following questions

1. What was your blood sugar level at [meal time/bedtime]?
2. What time did you check your blood sugar level at [meal time]?
3. What did you eat at [meal time]?
4. Did you administer insulin?
5. Who were you with when you checked/should have checked your blood sugar?
6. Where were you when you checked/should have checked your blood sugar?
7. How was your mood when you checked/should have checked your blood sugar?
8. How was your stress level when you checked/should have checked your blood sugar?
9. How was your energy level when you checked/should have checked your blood sugar?

10. Were any of these things happening at the time you checked/should have checked your blood sugar: Rushing; feeling tired of diabetes; feeling sick; on the road; really hungry; wanting privacy; busy and didn’t want to stop; without supplies; feeling low; feeling high; having a lot of fun; tired

#### How will the Questions asked to a Teen be stored, e.g., will they be hard-coded (and thus not extensible without changing the program) or database-driven (and thus extensible without changing the program)?

1. All questions will be stored in a database and will be access using a custom Content Provider component.




#### How will a Teen choose with which Follower(s) to share their Check-In data? Likewise, how will a Teen choose which elements of their Check-In data to share? 

1. An activity will display all the application followers.The teen can then grant permission to the followers that they want to share check in data with. 

####  Will the app’s sharing capabilities be integrated with social media sites, such as Facebook, Instagram, Vine, Twitter, etc.?

1. Not in this version

How will the app provide feedback to the teen on their blood glucose data, behavioral data, and missing Check-In data? Will the Feedback be pushed to the device or pulled from the server?  

How often should data be aggregated to communicate improvement or decline over time to the Teen or their Followers?

How will the app provide individualized notifications to the teen based on patterns of Check In data, such as too many high or low blood glucose values, behavioral data, and missing data? (Note: High blood glucose values > 150, low blood glucose values < 70)

How will Feedback data be transferred from a Teen's device to their Followers?

How will another Teen or Follower be notified that a Teen has shared Feedback? What will this notification look like?

How will Feedback data be securely transferred to/from the server and shared only with the right Followers?


How, when, and how often will the Teen or Follower user enter their account information? For example, will the user enter this information each time they run the app? Will they specify the information as part of a preference screen?

What user preferences can the user set? How will the app be informed of changes to these user preferences?

How will the app handle concurrency issues, such as how will periodic updates occur - via server push or app pull? Will the data be pulled from the server in multiple requests or all at one time?

How will the app use at least one advanced capability or API listed above? For example, will an animation be created to demonstrate app usage? Will Teens be allowed to take pictures of meter readings and share them to their Followers? Will push notifications from Followers be used to prompt Teens to share their data?

Does the app really require two or more fundamental Android components? If so, which ones? For example, this app might benefit from using a ContentProvider (e.g., to store Questions) or from using a background Service that synchronizes local and remote data only when the device is connected to a WiFi network.
















