Welcome to the zim-android-mockapp wiki!

This wiki is dedicated to the development of a android app as complement to the [Zim desktop wiki](http://zim-wiki.org).


Goal
----

**The goal:** develop an application for Android that can access a zim notebook on the local drive of the device.

The files should be shareable by specialized solutions like dropbox and owncloud.

By comparison an app that interfaces to a server version would be much easier,but would also be less valuable because it causes the problem that you need to deploy a private or public server. However a mobile web version of zim is an intermediate step in the development plan.


Implementation
--------------

To avoid developing multiple implementations of common zim functions goal is to include python code from the desktop application.

To allow re-use of the same code for a server based version, try to use html and javascript for the user interface where practical.

Pre-liminary investigations indicates that the "kivy" framework would allow for deployment of an app written in python and embed an android webview for the interface. But this is not a given - if other frameworks fit the description that is fine as well.

See [Deployment](Deployment)


Milestones
----------


### Milestones for packaging

1. PACK-1: Demo mock app packaged as an android application
	a. Incude python code of the mock-app
	b. show a webview to show the html output
	c. Demo: clicking link in view → python code call → read file from disk
2. PACK-2: Source and full documentation for the demo app available
	a. Source available in public repository with open source license
	b. Where to get and how to install pre-requisites
	c. Commands to build application package
3. PACK-3: Integrate real zim code into the demo app - depends on UI-3
	a. Build real app for testing
4. PACK-4: Package application according to standard for google play app store


### Milstones for html interface

1. UI-1: Attractive HTML mockup  of interface
	a. Attractive HTML interface for mobile usage
	b. Write down navigation model of the application -- [Navigation](Navigation)
	c. Test usability using the mock application in server mode
2. UI-2: Server version running static HTML interface
	a. Integrate interface into server version of zim
	b. Test usability with zim server mode
	c. Ensure zim server mode runs without gtk / gobject dependencies
3. UI-3: Notebook editable through html interface
	a. HTML/javascript editor for editing page source -- [Editor](Editor)
	b. Suppport for PUT request in zim server
	c. HTML for moving / renaming / new page + server commands
	d. Test usability with zim server mode

