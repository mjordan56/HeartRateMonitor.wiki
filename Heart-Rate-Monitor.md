Welcome to the HeartRateMonitor wiki!

#### Overview

There are several goals that I have for this project:

- Get more experience developing iOS apps.
- Get more experience using the Swift programming language.
- Gain experience converting an existing Objective-C iOS app to Swift.
- Learn how to use the CoreBluetooth library using Swift.
- Learn about IoT and Bluetooth programming.
- Explore programming Bluetooth LE iOS apps using Swift.

#### Background

I found a great introduction to Core Bluetooth tutorial by Steven Daniel on the Ray Wenderlich web-site; [Introduction to Core Bluetooth: Building a Heart Rate Monitor](http://www.raywenderlich.com/52080/introduction-core-bluetooth-building-heart-rate-monitor). I used this tutorial as the basis for this project. The tutorial was posted on December 13, 2013 and is written in Objective-C. The code Mr. Daniel provides is a good starting point for my project as it demonstrates the core elements of writing an iOS application that will communicate with a Polar H7 heart rate sensor. I reproduced the code in the tutorial to make sure I understood the basics of the app and to verify that I had a working app to refer to before beginning my Swift version of the app.

#### Comments

- The tutorial app merged the model and controller elements of the app. My first task is to separate the model from the controller.