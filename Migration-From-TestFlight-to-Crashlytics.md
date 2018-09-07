In order to migrate all data (readings, treatments, settings, etc.) from Spike TestFlight to the new Spike Crashlytics please perform the following steps. 

Do this **before** you install the new Spike Crashlytics version. To install the new Spike Crashlytics version please follow this tutorial https://github.com/SpikeApp/Spike/wiki/Installing-Spike-Using-App-Center

## Download iMazing

iMazing is a free app compatible with Windows and Mac. It allows the user to extract data from apps and will be used to get a backup of Spike's TestFlight database so we can later import it into Spike Crashlytics. Please head over to https://imazing.com/download and download/install iMazing on your PC (compatible with MAC and Windows).

## Install iMazing

First install iMazing. If you're on a Mac just drag the iMazing app to your Applications folder. If you're on a PC just click the installer and follow the on-screen instructions.

[[https://spike-app.com/wiki/images/migration/iMazing01.jpg]]

## Export Spike's TestFlight Database

Now open iMazing and if it asks you to register just press "Later". There's no need to buy iMazing to perform the Spike migration.

[[https://spike-app.com/wiki/images/migration/iMazing02-a.jpg]]

Connect your phone via USB to your PC, select it on the left menu and go to "Manage Apps".

[[https://spike-app.com/wiki/images/migration/iMazing03.jpg]]

Select the tab "Device" to manage apps installed on your device, in this case we will manage the old Spike TestFlight.

[[https://spike-app.com/wiki/images/migration/iMazing04.jpg]]

Scroll until you find Spike, right click on it and select "Backup App Data". 

[[https://spike-app.com/wiki/images/migration/iMazing05.jpg]]

Select the destination folder where you want to save Spike's TestFlight database (Desktop is a good candidate) and then click "Next".

[[https://spike-app.com/wiki/images/migration/iMazing06.jpg]]

Click "Ok" on the next screen.

[[https://spike-app.com/wiki/images/migration/iMazing07.jpg]]

Now let iMazing perform the backup. Depending on the amount of overall data you have on your phone and your phone's speed, this can take a while.

[[https://spike-app.com/wiki/images/migration/iMazing08.jpg]]

After the backup is finished just click "Close Window" and then close iMazing completely, we don't need it anymore. You can also uninstall it if you want. If you're on a Mac you can use the AppCleaner app to uninstall iMazing and the backup you just created so you can save some space on your hard disk drive https://freemacsoft.net/appcleaner/

[[https://spike-app.com/wiki/images/migration/iMazing09.jpg]]

Now navigate to the folder where you asked iMazing to backup Spike's data, in this case Desktop, and you will see an .imazingapp file.

[[https://spike-app.com/wiki/images/migration/iMazing10.jpg]]

Rename the .imazingapp extension to .zip

If you can't see file extensions on your PC please follow these links to learn how to enable them:

Windows: https://www.howtogeek.com/205086/beginner-how-to-make-windows-show-file-extensions/

Mac: http://www.idownloadblog.com/2014/10/29/how-to-show-or-hide-filename-extensions-in-os-x-yosemite/

[[https://spike-app.com/wiki/images/migration/iMazing11.jpg]]

Now extract the zip file and navigate to Container -> Library -> Application Support -> com.spike-app.spike -> Local Store and email the spike.db file to yourself.

[[https://spike-app.com/wiki/images/migration/iMazing12.jpg]]

You can now safely delete (uninstall) the Spike TestFlight app from your phone and install the Spike Crashlytics app (tutorial here https://github.com/SpikeApp/Spike/wiki/Installing-Spike-Using-App-Center).

## Import Spike's Database into Spike's Crashlytics Version

Before you restore the database please open Spike Crashlytics version, accept all initial popups and leave the app opened.

Now that you've e-mailed yourself the old Spike database, open the e-mail directly on your phone using the Mail app.

[[https://spike-app.com/wiki/images/migration/iMazing13.jpg]]

Press and hold on the Spike's database file until a menu appears. On that menu select "Copy to Spike".

[[https://spike-app.com/wiki/images/migration/iMazing14.jpg]]

[[https://spike-app.com/wiki/images/migration/iMazing15.jpg]]

The new Spike Crashlytics version will open and will ask you if you want to import the database. Select "YES".

[[https://spike-app.com/wiki/images/migration/iMazing16.jpg]]

Spike will now restore your database and present you with the following screen after the operation is completed.

[[https://spike-app.com/wiki/images/migration/iMazing17.jpg]]

For changes to take effect just close Spike from the app switcher and open it again or restart your phone and open Spike.

## Re-pair Transmitter

If you're using Spike in master mode (connected to a CGM transmitter) and you're experiencing connection issues with your transmitter please follow these steps. If you're using Spike in follower mode you don't need to follow this part of the tutorial.

If you're using MiaoMiao, G4, BlueReader, LimiTTer or Transmitter PL and your transmitter is not connecting to Spike after a database restore, please go to Spike's Main Menu -> Transmitter and press "Forget" (if available) and then "Scan" at the bottom of the screen.

If you're using G5, G6 or BluCon and your transmitter is not connecting to Spike after a database restore:

1. Go to iOS Settings -> Bluetooth press the (i) icon next to your transmitter and the press "Forget".
2. Soft reset your phone. For all iPhone models below the 7 (not included) just press and hold the power and home buttons at the same time and keep them pressed until your phone reboots and you see the Apple logo. As soon as the logo appears you can release both buttons. For iPhone 7 & 8, press and hold the power and volume down buttons at the same time and keep them pressed until your phone reboots and you see the Apple logo. As soon as the logo appears you can release both buttons. For iPhone X, briefly press and release the volume up button, then immediately press and release the volume down button, and then press and hold the power button until the phone reboots and you see the Apple logo. As soon as the logo appears you can release the power button.
3. Open Spike, go to the upper right "three dots" menu and press "No Lock". This will prevent your phone from locking the screen.
4. Keep Spike open without locking your device or navigating to another app. Leave Spike in the foreground.
5. A few minutes afterwards you'll get a new pairing request. Accept it (be fast, it only appears for a few seconds if your transmitter is a Dexcom). If you're using BluCon be sure to reset it by pressing the small button on the upper side of the transmitter until a red light flashes.

All done!