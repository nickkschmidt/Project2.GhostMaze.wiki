The following are components of the project that are not working:

1. **Firebase database read/write.**
We created a Firebase database and linked it to our project, but we come across errors that occur when attempting to run parts of the code that involve reading or writing to the database. Based on the Logcat log for our project, it seems that the Firebase application isn't being properly initialized when a read or write to/from the database is called. However, we do clearly initialize the Firebase app in the OnCreate() method of our project that initializes other parts of the code. There is a screenshot below that shows that the initialization of the Firebase app is in our code, and also the Logcat log for our project that gives us the "Firebase has not been initialized" error:

![firebaseerror2](https://github.com/nickkschmidt/Project2.GhostMaze/assets/152237479/8b81e2dd-ffe3-48ae-82c4-5ceec62c8db2)


2. **JUnit Testing for MainActivity Class**
Our JUnit testing code for our Ghosts class and FirebaseScoreManager class both work as intended. Screenshots for these test classes are in the Item 1E section of the wiki. However, we were not able to get a successful run of any of the MainActivity JUnit test classes. We looked around extensively and could not find a solution. The error we get when attempting to run any of these test classes from the MainActivity class is a Stub! error. We are aware that this error entails not having an environment for the code to run in. We are not sure why this is the case when running our JUnit test classes. Below is a screenshot of the error:

![Testfail](https://github.com/nickkschmidt/Project2.GhostMaze/assets/152237479/bb0493ec-e5f7-47f9-bc3e-c9cb6ae20dea)


3. **Javadoc Generation**
The last portion of our project that isn't working is the generation of the HTML Javadoc file that we were intended to host on this GitHub page. We commented our entire project using the Javadoc format and checked this format for each of the comments to make sure this wasn't the issue when generating the HTML file. When attempting to generate the HTML file, we get an error that implies the android.* packages were not being found. We looked around for an answer and could not find any solution that worked for our case. To reiterate, our code was commented using Javadoc format, but we were not able to get a Javadoc HTML file to generate. Errors below:

![javadocerror2](https://github.com/nickkschmidt/Project2.GhostMaze/assets/152237479/01781e67-2447-44ae-9552-75832f3bfefb)
![javadocerror](https://github.com/nickkschmidt/Project2.GhostMaze/assets/152237479/7d12bacf-be97-41d1-bf13-92904bf9d22c)


The rest of the application is working as intended. There are a few features that we would've liked to add, such as a welcome screen, but we did not have enough time to implement these extra things. All in all, the app works, but there are a few features that need to be refined.
