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

> _<h2>DATASET</h2>_

![5](https://user-images.githubusercontent.com/33215256/86013365-090ea880-ba5a-11ea-9e31-0f5bb00c8331.PNG)


<br></br>

> _<h2>MOBILENET V2</h2>_


![6](https://user-images.githubusercontent.com/33215256/86013533-365b5680-ba5a-11ea-925e-3666ee6f295e.PNG)
![7](https://user-images.githubusercontent.com/33215256/86013541-38bdb080-ba5a-11ea-9419-bb7d97a9152d.PNG)



````
We use Mobilenetv2.

retrain conditions are 
Training steps: 4000
Learning rate: 0.01
Testing percentage: 10% of Dataset
Validation percentage: 10% of Dataset
Train batch size: 100
Test batch size: entire test set
Validation batch size: 100

````
<br></br>

> _<h2>Detection Result</h2>_

![8](https://user-images.githubusercontent.com/33215256/86013822-89350e00-ba5a-11ea-91b7-02ed9ecd91b7.PNG)
![9](https://user-images.githubusercontent.com/33215256/86013848-90f4b280-ba5a-11ea-8deb-16adc238fc72.PNG)

````
As a result of retraining with MobilenetV2 with 2800 datasets, the third photo showed the highest jump shot probability with 95%.

````
<br></br>
> _<h2>DO Jumpshot demo</h2>_

![last](https://user-images.githubusercontent.com/33215256/86014364-33ad3100-ba5b-11ea-8254-8ca59f7bb50d.PNG)

<br></br>

> _<h2>Marketing plan with STP</h2>_

![DOJumpshot_marketing](https://user-images.githubusercontent.com/33215256/86014552-73741880-ba5b-11ea-8462-59c99661065e.PNG)


<br></br>
