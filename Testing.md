# Testing page

This page will be used to discuss the testing done during my game's development.
During the development of my game I made sure to test each and every change by running the code and noting any issues I may have encountered. 

This allowed me to find and eliminate the issues in my code, for example wrong output being shown such as below:

![image](https://user-images.githubusercontent.com/114756188/216495867-c721a401-8ea5-4bfe-9f46-d7a70f8730e0.png)

This issue was caused by me not including the following code:

choiceMade = sc.nextLine(); - choiceMade is the name of my choice string. sc is the scanner name and nextLine(); is used to recieve input from the user.


