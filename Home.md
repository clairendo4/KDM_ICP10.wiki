**Welcome to the KDM_ICP10 wiki!**

***

**OBJECTIVES**

***

For this ICP, our objective is to see how our model changes in terms of accuracy and predictions when we alter the values of some hyper parameters like the test/train ratio, dropout ratio, number of layers, batch size and sample size

***
**IMPLEMENTATION**

***
**1)Make sure that you can run the source code.**
The source code was successfully ran

***

**2)Change the following hyper parameters in the source code and compare your results with the original model:**

***

**a.change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).**

***

Since we are comparing with the original train/test ratio, let us display what we had
Our test accuracy for the original test/train ratio is 0.9044444561004639
we will now change our train/test ration to 80/20 and observe
here we are giving more data for training and less for testing
**model evaluation with test/train ratio as 0.20**
**Results**
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/4.png)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/5.png)
 from the above results we can see an accuracy of 0.9302083253860474 which is slightly higher that the initial accuracy, hence we can say, increasing the training data might improve on test accuracy
b.Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.
Adding one more layer(6)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/6.png)
We currently have 3 deep layers, let us add one more layer and see how the model will behave
Result of evaluation of model and prediction(7)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/7.png)
We noticed an accuracy of 0.9347916841586958 which is very close to the initial accuracy of our model, prediction arrays don’t show much change as well

Removing one layer(8)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/8.png)
Reducing the layers to 2 and observing what happens
Results(9)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/9.png)
We reduced one layer and noticed a drop in accuracy to 0.9179166555404663
c.Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.
Here I have changed the dropout ratio from  0.5 to 0.4 (10)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/10.0.png)
This gives us an accuracy of  0.9223611354827881
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/10.png)
Slightly lower than our initial accuracy, slight change in prediction arrays  as well Increasing the drop out ratio from 0.5 to 0.9(11)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/11.png)
Result(12)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/12.png)
Increasing the dropout ratio didn’t have a huge effect on the accuracy as it stayed within the 92% range, the accuracy was 0.9262499809265137

***

**d.Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model.**

***

Reducing the sampling of negative and neutral tweets to 5000(13)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/13.png)
Results(14)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/14.png)
We notice a drop in accuracy to 0.8812962770462036 and we can say because the positive tweets are more than the neutral and negative tweets by 3000 this affected the accuracy
 e.Change the batch size and report the difference in model performance if any.
Increasing the batchsize to 425(15)
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/15.png)
The model had a drop in accuracy to 0.9168055653572083 and causes some noise
 f.Report all the changes into a tabular form for easy comparison.

![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/table2.png)

**CHALLENGES FACED IN THIS ICP**

***

No challenges were faced in this ICP

***

**WHAT I LEARNED IN THIS ICP**
In this ICP, I learned hands on training with sentiment analysis using reviews from a clothing store, i could see how some hyper parameters affect how your model will be trained an the accuracy. I understood how important it is to balance the sample size between positive,neutral and negative tweets from our data set

***

**video link**

***

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=09482e30-c83e-44a3-9cd9-ad0a003704c0
***

**SCREENSHOT OF GITHUB REPOSITORY**
![](https://github.com/clairendo4/KDM_ICP10/blob/main/SCREENSHOTS/GITHUB.png)