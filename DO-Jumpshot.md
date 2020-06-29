***
# DOJumpShot! 
***

> _<h2>JUMPSHOT DETECTION</h2>_

![DOJumpshot_intro](https://user-images.githubusercontent.com/33215256/86012747-4f173c80-ba59-11ea-805e-d0c611c36ed0.PNG)


<br></br>

> _<h2>MODEL: TRANSFER LEARNING</h2>_

![2](https://user-images.githubusercontent.com/33215256/86012885-7968fa00-ba59-11ea-94a6-d4ff486d265d.PNG)

````

We did not plan the model from scratch, but created the model through transfer learning from a previously trained model.


````
<br></br>

> _<h2>MODEL: FINE-TUNING PROCESS</h2>_

![3](https://user-images.githubusercontent.com/33215256/86013294-f3997e80-ba59-11ea-81aa-8bf11a7775d7.PNG)


<br></br>

> _<h2>API Reference</h2>_

````
-In the demo app, inference is done using the TensorFlow Lite Java API.
Mobile Classification: https://github.com/googlecodelabs/tensorflow-for-poets-2
Camera 2 API: https://github.com/googlearchive/android-Camera2Basic

````
<br></br>

> _<h2>Installation</h2>_

````
To run the demo, a device running Android 5.0 ( API 21) or higher is required.
- Windows standard
  1. Run android Studio 
  2. Go to DOJumpShot/app/src/main/java/com/example/dojumpshot 
  3. Android OS Connect and run the device

````
<br></br>

> _<h2>How it works</h2>_

````
Just press the ‘Picture’ button – application will keep checking the threshold value.

If jump accuracy exceeds the value of threshold, take a picture automatically. (Threshold: 0.9)

Taken photos will be saved in your gallery folder named ‘DOJumpShot’.


````
<br></br>

