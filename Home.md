***
# DOJumpShot! 
***

> _<h2> Project Title</h2>_
```

- Camera application to take jumping photos using mobile deep learning technique.

```
<br></br>

> _<h2>Project Outline</h2>_

````

IT is An example Android application using TensorFLow Lite. 
The demo is a sample camera app that classifies images continuously using either a quantized Mobilenet model.
The demo app classifies frames in real-time, displaying the top most probable classifications. It also displays the time taken to detect the object.
As a result of classify, if the jump shot is more than 80%, it is automatically pictured and saved as an album automatically.


````
<br></br>

> _<h2>Tech/framework used</h2>_

````
TensorFlow Lite -> Mobile Deep Learning Tool
TensorFlow Hub -> Deep Learning Models & Datasets Platform
Android Studio -> Mobile Application IDE
Camera2API -> Android camera API

````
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

> _<h2>Code Example</h2>_

 step1) Retrain     (DOJumpShot/Retrain/inceptionv3_retrain.py)<br></br>

    - Number of images: 2800<br></br>
    - Training steps: 4000<br></br>
    - Learning rate: 0.01<br></br>
    - Testing percentage: 10% of Dataset<br></br>
    - Validation percentage: 10% of Dataset<br></br>
    - Train batch size: 100<br></br>
    - Test batch size: entire test set<br></br>
    - Validation batch size: 100<br></br>
<br></br>

 step2) Optimization     <br></br>

    1.	Remove unnecessary nodes       (DOJumpShot/Retrain/inceptionv3_retrain.py)<br></br>
![remove node](https://user-images.githubusercontent.com/33215256/85279384-4d7dcf80-b4c1-11ea-8621-cabd2ccb05ba.png)
<br></br>
<br></br>

    2.	Convert into TFLite            (DOJumpShot/Retrain/inceptionv3_retrain.py)<br></br>
![convert tflite](https://user-images.githubusercontent.com/33215256/85277923-2cb47a80-b4bf-11ea-8a72-9dc9da4011b9.png)
<br></br>
<br></br>

 step3) Integrating deep learning model into Android Studio<br></br>

    1.	Upload the mobilenet_v2_2800.lite and label.txt created as a result of retrain and optimization.<br></br>

    2.	Classifies a frame from the preview stream<br></br>

![classifies a frame from the preview stream](https://user-images.githubusercontent.com/33215256/85278439-ef9cb800-b4bf-11ea-86c1-848bcf07d0be.PNG)
<br></br>

    3.	If jump accuracy exceeds the value of threshold, take a picture automatically. (Threshold: 0.9)<br></br>

![threshold가 0 9이상이면 자동촬영](https://user-images.githubusercontent.com/33215256/85279179-f7109100-b4c0-11ea-9b73-090dcf2c14bc.PNG)
<br></br>

