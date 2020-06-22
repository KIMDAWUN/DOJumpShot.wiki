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

````
 step1) Retrain
    - Number of images: 2800
    - Training steps: 4000
    - Learning rate: 0.01
    - Testing percentage: 10% of Dataset
    - Validation percentage: 10% of Dataset
    - Train batch size: 100
    - Test batch size: entire test set
    - Validation batch size: 100

