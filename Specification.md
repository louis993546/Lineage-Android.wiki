# Specification

This document list out all the specifications of the project.

## Platform

This will needs to be available on Android.

## Terms

- Modules

    Modules is a collection of videos. They have no names, just known as "Module 1 (English)" and "Module 2 (English)" right now.

- Access code

    Access code is a string with non-specific length. Each Access code is associate with 1 school.

## Features

### App needs to be able to run on low-end devices

The app needs to be able to be run on low end and/or old devices. Minimum SDK level should be 15 (Ice Cream Sandwich 4.0.3) and target SDK level should be 27 (Oreo 8.0). However, since older versions of Android is getting less and less common, minimum SDK level can be negotiated if really necessary. Also, it should be "Android Go"-compatible once it is available to the public.

### Allow users with access code to access specific modules and it's content

The user is required to provide the access code to access the content. They only need to enter access code when the code is not presented in the device (e.g. first install, the app has been wiped, etc). Based on the access code, videos and their corresponding modules will be returned accordingly.

### Automatically download the latest content in background

Videos will be uploaded regularly, and the app should check if new videos are available in the background every day and download the latest videos if available. If schedule checking or video download cannot be completed (e.g. no internet access, insufficient storage, etc), notification(s) should be presented to remind the user to act accordingly.

### Offline access to content

The user should be able to access downloaded videos without internet access. Those videos should be stored in Cloudinary, and the app should download them accordingly.

## Other details

- The UI needs to be available in English and Hindi, more languages can be added based on the expansion of the project
- The app needs to be able to be downloaded in Google Play Store
- The app and the API needs to be open source, except for the host of the server and the contents
- The app will be written in both Java and Kotlin on Android Studio
- Analytics and crash reporting system are also required, and the user should be able to opt-out from analytics.
- Video files on Cloudinary are in .mp4 format.

## Deadline

Needs to be completed by December 2017