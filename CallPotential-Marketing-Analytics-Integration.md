This sdk can be used by your website in order to send enriched lead data into the CallPotential system to associate with existing customers and leads.

This end point should be called after the initial creation of a lead within your property management system.  We only need to receive the first creation message if you have a multi-step lead creation process as we will disregard duplicate messages being transmitted into the CallPotential end point.

It is also recommended that if your lead creation process utilizes multiple pages from when a visitor enters your site via PPC link that the information being transmitted be stored until the lead is successfully sent to the PMS.  For instance if the user clicks a Google Ads link and then navigates around the site before reserving a unit then it is unlikely the URL information from Google including GCLID will still be part of the URL.  Therefore this information should be stored within the visitors session until it is transmitted to CallPotential.  If you wish to store this longer for subsequent visits you also have the ability to store this in a cookie for return visits.

Here is a video walking you through how to utilize the SDK.

[https://youtu.be/BnrGEGGj7kY](https://youtu.be/BnrGEGGj7kY)