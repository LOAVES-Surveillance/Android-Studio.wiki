# Welcome to the Loaves Surveillance Android application.  

## Enabling Google Drive API for Android

You first need to let Google Drive know that you will be letting your Android application edit files. Drive API requires OAuth2.0 for authentication.

Go to [APIs Console](https://console.developers.google.com/iam-admin/projects) and make your own project.

Search for ‘Google Drive API’, select the entry, and click ‘Enable’.

Select ‘Credentials’ from the left menu, click ‘Create Credentials’, select ‘OAuth client ID’.

Now, the product name and consent screen need to be set -> click ‘Configure consent screen’ and follow the instructions. Once finished:

Select ‘Application type’ to be Android.

Enter an appropriate name.

In Android Studio on the right side of the window you will see a `Gradle` sideways.  Click that.  Then expand loaves-surveillance->Tasks->android and double click on signingReport.  The Run pane at the bottom should show up and do a build.  In that task copy the `SHA1` string that has the format 12:34:56:78:90:AB:CD:EF:....  

Input the `SHA1` string into the appropriate place.

Input your package name.

Click ‘Create’.

## Installing the app

Connect your android device to your PC.  In settings, tap developer options until developer options is enabled.  Then inside the developer options menu, enable USB debugging.

Click run on android studio and specify the android device. This will allow you to install the android application on your phone.