# ICP 12

## Objective

1) Solve the data imbalance issue with either random Undersampling or random oversampling.

2) Report on the new class ratio

3) Compare the model performance on this modified data. 

## Results

### Using Random Oversampling, the size of the minority dataset increased.

Initial dataset:

![](https://github.com/saxena-anshit/ICP12/blob/master/ss/1.JPG)

Code to carry out random oversampling

![](https://github.com/saxena-anshit/ICP12/blob/master/ss/2.JPG)

Modified Dataset:

![](https://github.com/saxena-anshit/ICP12/blob/master/ss/3.JPG)

### Changes in test size

| Without Random Oversampling | test size = 0.15 (original) | test size = 10 | test size = 20 |
| :------: | :------: | :------: | :------: |
| | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/16.JPG) | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/17.JPG) | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/18.JPG) |
| | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/5.JPG) | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/7.JPG) | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/9.JPG) |


| With Random Oversampling | test size = 0.15 (original) | test size = 10 | test size = 20 |
| :------: | :------: | :------: | :------: |
| | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/19.JPG) | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/20.JPG) | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/21.JPG) |
| | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/11.JPG) | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/13.JPG) | ![](https://github.com/saxena-anshit/ICP12/blob/master/ss/15.JPG) |

In general, we are getting higher model accuracy with random oversampling but lower test accuracy because of overfitting.
Also, increasing the test size to 0.20 is giving better results.