# How to add multiple invitees to events using Salesforce1 mobile app

We all know when Shared Activity feature is enabled in your Salesforce org, you can add multiple invitees/attendees in an Event. However currently you can only add one event invite/attendee in Salesforce1 mobile app. many users out there need this function to be available in Salesforce1 mobile, there is a Salesforce Idea at https://success.salesforce.com/ideaView?id=08730000000l43cAAA

It is a Salesforce1 app limitation and we don't know when this feature will become available in Salesforce1. 

Alternatively there are two custom solutions available:

1. Visualforce page + Javascripts solution - check out this excellent article by KK Ramamoorthy's https://medium.com/salesforce-sage/how-to-add-invitees-to-events-using-salesforce1-mobile-app-6a52faafc0cb#.wfafa9hvh

2. Use the latest Lightning component.  

* Step 1: Build a Lightning component supports multi event invitees.
* Step 2: Build a Visualforce page which works as a container for the Lightning component.
* Step 3: Create a quick action which links to the Vf page created above.
* Step 4: Add the quick action to the desired Event page layout.
   
![](http://imagizer.imageshack.us/v2/640x480q90/921/vDyFAe.jpg)&nbsp;&nbsp;&nbsp;
![](http://imagizer.imageshack.us/v2/640x480q90/923/y1ws5d.jpg)

![](http://imagizer.imageshack.us/v2/640x480q90/922/g17pgo.jpg)&nbsp;&nbsp;&nbsp;
![](http://imagizer.imageshack.us/v2/640x480q90/922/oRdLFi.jpg)