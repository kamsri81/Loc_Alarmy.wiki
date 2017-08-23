## Overview

Welcome to the Loc_Alarmy Android app wiki!

Loc_Alarmy is an open source android application which enables the user to schedule alarms and task reminders which are location aware.Loc_Alarmy is great for people who are travelling either on a holiday or on a business travel.It enables  to schedule alarms that will  ring only when the user is at a particular location(e.g If you want the alarm to ring only when you are home and not bother you when you are out of home on a holiday).At the same time it can also function like a typical alarm clock without any location awareness.

Additionally it also acts as a task reminder which reminds the user of the tasks to perform when they enter or exit a location.Great for people who want to be reminded of their tasks when entering work or entering home. 

## ScreenShots
[[/images/screenshot8.png|width=200px]]
[[/images/screenshot7.png|width=200px]]
[[/images/screenshot3.png|width=200px]]
[[/images/screenshot2.png|width=200px]]
[[/images/screenshot6.png|width=200px]]
[[/images/screenshot5.png|width=200px]]
[[/images/screenshot4.png|width=200px]]
[[/images/screenshot1.png|width=200px]]

## Features 
* Compiled and tested to work on Android SDK 23 and higher.
* Ability to select learning a user location using cellids or google play location services depending on the availability of interent connection.
* Ability to set location based alarms which trigger only when the specific conditions are met.
* Configurable snooze times,Alarm volume,vibration enabling for individual alarms.
* Ability to set task reminders when a region is entered or exited.
* Configurable option to select the number of times to repeat the task reminder.

## Permission information
        The application requires the following permissions:
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.WAKE_LOCK"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_SETTINGS" />
    <uses-permission android:name="android.permission.CHANGE_CONFIGURATION" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.VIBRATE"/>
    <uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES"/>

## Code Logic
* The Application consists of a main UI component and a remote service component .
* The file "RemoteService.java" is the remote service component which acts as the location engine.
* The other files form a part of the main UI component  which handles the interaction with the user.The main UI communicates   with the remote service to receive location updates via a client-server communication model.
* The main UI component consists of several fragments to handle different tasks.The file "AddAreaFragment.java" handles creation and learning of a new area.The "AlarmListFragment.java" displays a list of created alarms.The "TaskReminderFragment.java" handles creation of different task reminders.
* Once an alarm is trigged by the alarm manager it is received in the onReceive() of "AlarmReceiver.java".
* The file "SetAlarmActivity.java" shows the settings for the creation of a new alarm.




