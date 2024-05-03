We have created and linked our database with our code. Screenshot below.

![firebasetest](https://github.com/nickkschmidt/Project2.GhostMaze/assets/152237479/68fee045-c04e-471b-8711-15fc2d75b49f)


However, when attempting to write to the database, we get an error with our code. The project builds fine, but we get a crash when a score is attempted to write to the database. The Logcat log in Android studio tells us we haven't initialized Firebase when the write is called, but we clearly have the Firebase initialization line in our code. We have looked for many different solutions for this test and we haven't found one that has worked yet. Screenshot of the Logcat log:

![firebaseerror](https://github.com/nickkschmidt/Project2.GhostMaze/assets/152237479/d709b5b7-0384-4fd2-ad6d-da8d983786fc)
