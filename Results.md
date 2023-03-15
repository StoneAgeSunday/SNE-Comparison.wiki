The results indicate that the IWE is a better SNE than the PWE, and the quality of the normal maps they produce corroborates this. For example, consider these respective estimations of the following ground truth normal map:
![image](https://user-images.githubusercontent.com/42184960/225343227-e447e037-740d-48ed-80d8-ee4ebff0e023.png)



Image-wide estimator's prediction:
![image](https://user-images.githubusercontent.com/42184960/225343436-b296265d-e6cd-4264-888e-5cb9059f7747.png)



Pixel-wise estimator's prediction:
![image](https://user-images.githubusercontent.com/42184960/225343710-5b90d69f-94ef-4014-a0c3-5054c5530c5d.png)


This, even though the IWE was trained for 2500 iterations while the PWE was trained for more than 8000. The example output images are contained [here](https://github.com/StoneAgeSunday/SNE-Comparison/tree/main/example%20output).