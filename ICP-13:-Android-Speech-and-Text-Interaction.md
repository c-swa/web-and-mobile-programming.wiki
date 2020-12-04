# Speech-To-Text and Text-to-Speech
This project is mostly about making an application that can use Google's voice interpreters to analyze and respond to user input that's given via vocal interaction.

# Summary
1. Speech-to-Text

The end user doesn't see the text they generate outside of the Voice Recording Intent- as it is purely processed by the application. But it does exist in the backend, and essentially the app just searches the content of the response and answers appropriately.

2. Text-to-Speech

Given the answers that are provided, the application will verbally provide a response in addition to writing out a response on the front page of the application.

# Details
This application is _extremely_ simple, and was very easy to build. The only difficult part I had trouble designing, was finding the appropriate place to put the app's logic. I found that the _onActivityRequest()_ function was the current best spot to place it. However, in future iterations, a separate method with the function built in would be better.

# Video
Below is a video explanation of how the code works, and an example run of the application.

[Find the video here.](https://www.youtube.com/watch?v=AK_DCB7CJ6U&feature=youtu.be)

# Screenshots
Below is the source code of what I wrote.

![onActivityResult()](https://github.com/c-swa/web-and-mobile-programming/blob/main/ICP-13/code_1.png)
![End of onActivityResult() and getCurrentTime()](https://github.com/c-swa/web-and-mobile-programming/blob/main/ICP-13/code_2.png)
![onCreate() method](https://github.com/c-swa/web-and-mobile-programming/blob/main/ICP-13/code_3.png)
---
Screenshots of the code running.

![Fully explained application.](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-13/Screenshot_20201203-224902.png)
![Another example of the application.](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-13/Screenshot_20201203-224813.png)