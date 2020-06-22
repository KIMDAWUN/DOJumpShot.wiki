> _<h2>Code Example</h2>_

###   step 1) Retrain  ( DOJumpShot/Retrain/inceptionv3_retrain.py )

    - Number of images: 2800<br></br>
    - Training steps: 4000<br></br>
    - Learning rate: 0.01<br></br>
    - Testing percentage: 10% of Dataset<br></br>
    - Validation percentage: 10% of Dataset<br></br>
    - Train batch size: 100<br></br>
    - Test batch size: entire test set<br></br>
    - Validation batch size: 100<br></br>
<br></br>

###   step 2) Optimization     

    1.	Remove unnecessary nodes  ( DOJumpShot/Retrain/inceptionv3_retrain.py )
![remove node](https://user-images.githubusercontent.com/33215256/85279384-4d7dcf80-b4c1-11ea-8621-cabd2ccb05ba.png)
<br></br>
<br></br>

    2.	Convert into TFLite  ( DOJumpShot/Retrain/inceptionv3_retrain.py )
![convert tflite](https://user-images.githubusercontent.com/33215256/85277923-2cb47a80-b4bf-11ea-8a72-9dc9da4011b9.png)
<br></br>
<br></br>


###   step 3) Integrating deep learning model into Android Studio

    1. Upload the mobilenet_v2_2800.lite and label.txt created as a result of retrain and optimization.

    2. Classifies a frame from the preview stream<br></br>

![classifies a frame from the preview stream](https://user-images.githubusercontent.com/33215256/85278439-ef9cb800-b4bf-11ea-86c1-848bcf07d0be.PNG)


    3. If jump accuracy exceeds the value of threshold, take a picture automatically. (Threshold: 0.9)

![threshold가 0 9이상이면 자동촬영](https://user-images.githubusercontent.com/33215256/85279179-f7109100-b4c0-11ea-9b73-090dcf2c14bc.PNG)
<br></br>
