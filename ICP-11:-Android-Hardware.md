# Assignment Details
For this assignment, the goal is to have an app interact with the Hardware services and permissions of the Android Device. Specifically, we worked with the Location, Camera, Audio, and Storage. Those permissions and services were used to place a marker on a map, take a photo using the camera, record audio and play it back, and lastly- save text to a file within the device's file-storage.

The difficulties I encountered when building this app were dealing with the differences between the Android Emulator, and physical Android Hardware. Specifically, the Audio-Recorder doesn't work on the Emulator, and I couldn't for a while get the Location Service to work with the physical device. 
I found out finally, that the cause of my issues stemmed from an incompatibility with the _GPS-PROVIDER_

# Application
So, with this application, at the *Main* screen, you have three buttons:
- 1. Locate Me
- 2. Take Photo
- 3. Record
- 4. Storage

*Locate Me* will take you to a map window, where it will use the device's location service to pinpoint it's location, and show it on the map with an image.

*Take Photo* will open a new view where you can open the camera, and it will allow you to capture a photo, that is then handed to the app. 

*Record* will record an audio track for you, and allow you to play it back.

 *Storage* will provide you with a text box, that you can input a String into, save it, and subsequently save it to the phone's storage. After saving to the storage, any new text saved will be appended to the end. 

# Video
The video hasn't been uploaded just yet, but you can find it [here](https://youtu.be/2HJIuTBIGPc) once it's uploaded.

# Screenshots
## Examples
Below is an assortment of images (all the example screenshots are first, and then the screenshots of the code are at the bottom.) They are full size, because unfortunately GitHub doesn't easily allow resizing of images in Markdown. Sorry.

![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/MainScreen.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/LocationScreen.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/CameraScreen.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/AudioStartRecording.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/AudioStopRecording.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/StorageSaveText.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/StorageViewText.png)

## Code
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/AudioRecordingActivity.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/CameraActivity.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/LocationActivity.png)
![](https://raw.githubusercontent.com/c-swa/web-and-mobile-programming/main/ICP-11/Mobile_Lesson4/Documentation/StorageActivity.png)
