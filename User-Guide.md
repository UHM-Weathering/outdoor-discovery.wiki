# User Guide
This is a guide on how to use Outdoor Discovery, as well as a list of security notes and disclaimers related to our software. Please be sure to read the guide thoroughly!

## Table of Contents
- [Installation](#installation)
- [Making an account](#making-an-account)
- [Signing in](#signing-in)
- [Viewing your profile](#viewing-your-profile)
- [Registering for events](#registering-for-events)
- [Security notes and disclaimers](#security-notes-and-disclaimers)
- [Creating and editing events](#creating-and-editing-events)

## Installation
To install Outdoor Discovery, you must first have web server with MySQL and PHP installed.  We recommend using a LAMP stack on Ubuntu 18.04.

Next, download the latest release of Outdoor Discovery and upload it to the parent directory of the web root.  The web root will vary depending on the system, but is usually /var/www/html by default on Linux.  For example, if your web root is /var/www/html, upload Outdoor Discovery to /var/www.  Note that you may have to change the name of the /html directory in the Outdoor Discovery source to match that of your web root.  It is important that you upload 

Next, create a database in MySQL for the project.  We recommend using phpMyAdmin for this, however, you can use other tools.  Once the database is created, load the SQL schema and data provided in /outdoor_discovery.sql.  We recommend that you also create a non-root MySQL user with access only to this database.

Next, modify line 9 of /includes/database.php to the database connection settings of your setup, using the template provided as a reference.

At this point, your installation of Outdoor Discovery is complete!  You can access the website by navigating to the server's IP address in your web browser.

## Making an account
By default, an admin account is provided.  Email: "admin@hawaii.edu" Password: "asdfASDF1".  We recommend that you change these login credentials.

To set up an account, click on the blue 'Sign up today!' button on our home page, pictured below.
![alt text](https://raw.githubusercontent.com/UHM-Weathering/outdoor-discovery/master/html/images/homepage.PNG "Home")

From there, you will be taken to a short form where you will give your email and a suitable password of your choice. Your password must be at least 8 characters long and contain at least 1 uppercase letter, 1 lowercase letter, and 1 digit. When you've completed filling out the fields, simply click the blue 'Register' button.
![alt text](https://raw.githubusercontent.com/UHM-Weathering/outdoor-discovery/master/html/images/signup.PNG "Sign Up")

Once you register your account, you will be taken to your profile page, pictured below. To learn more about your profile page, more information is included [below](#viewing-your-profile).

## Signing in
Signing in is simple. On the home page, click on the blue 'Sign In' button in the upper right hand corner.

You will be prompted to enter your email and password that you specified when you initially registered your account. After entering this information, click the blue 'Submit' button.
![alt text](https://raw.githubusercontent.com/UHM-Weathering/outdoor-discovery/master/html/images/login.PNG "Sign In")

To sign out, click the blue 'Sign Out' button in the upper right hand corner.

## Viewing your profile
You are initially taken to your profile page when you sign in. However, if you have navigated away from your profile, you can click on the 'Profile' tab in the top navigation bar.
![alt text](https://raw.githubusercontent.com/UHM-Weathering/outdoor-discovery/master/html/images/profile.PNG "Profile")

Your profile will display your account information and which events you have signed up for. From your profile, you can un-register from an event that you have chosen by clicking the gray 'Unregister' button next to the corresponding event.

## Registering for events
To register for an event, click on the 'Events' tab in the top navigation bar. This will take you to a page of available events to sign up for. Scrolling through this page will allow the user to view which events are available. To view a specific event's details, simply click on an event's title.
![alt text](https://raw.githubusercontent.com/UHM-Weathering/outdoor-discovery/master/html/images/eventlist.PNG "Event List")

This will bring up a new page that shows the description and cost for that particular event, as well as how many available spaces are left.
![alt text](https://raw.githubusercontent.com/UHM-Weathering/outdoor-discovery/master/html/images/eventinfo.PNG "Event Info")

## Creating and editing events
To create or edit an event, you must be logged in to an admin account.

To create an event, click on the 'Add Event' tab in the top navigation bar. This will take you to a form which will request the event name and details. When you are finished filling out all the fields, click the 'Create Event' button at the bottom of the form.
![alt text](https://raw.githubusercontent.com/UHM-Weathering/outdoor-discovery/master/html/images/addevent.PNG "Add Event")

To edit an event, click on the 'Events' tab in the top navigation bar. This will take you to the existing events page, where you will see gray 'Edit Event' buttons next to each event. Click the corresponding event's button to edit the event's details.
![alt text](https://raw.githubusercontent.com/UHM-Weathering/outdoor-discovery/master/html/images/editevent.PNG "Edit Event")

## Security notes and disclaimers
Outdoor discovery was designed to have most of it's files not accessible to end users, i.e. located outside of the web root.  Care should be taken to ensure that only the files in the /html directory are accessible to the end user.

As with any open-source project, there is an inherent security risk of having your password related functions being part of the public record.  Therefore, password related functions in /includes/user.php should be modified by a competent web developer.

Outdoor Discovery is provided "as-is" with no guarantees of completeness, accuracy, usefulness or timeliness, and without any warranties of any kind, express or implied.  Use Outdoor discovery at your own risk, we cannot be held responsible for any damages resulting from use.

## Copyright
Copyright 2020 Team Weathering

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.