Providers within ProteanCMS allow for the ProteanCMS Platform to integrate with 3rd parties in a consistent way. Allowing code to be deployed for the specific 3rd party independently and not held within the main library.

Providers can be written by anyone however a number of providers are already commercially available from Eonic Digital LLP.

Providers are compiled DLL's and can be written in C# or VB.Net they are initiated using reflection based on local config settings, and each has a consistent set of interfaces.

Providers may also come with corresponding XSLT files both frontend and for the admin system to make features available, additions to the adminmenu.xml may also be required for additional admin facilities.

There are currently 4 functionalities that can be integrated using the Provider Model.

## Membership
The ability to syncronise the logon details with a 3rd party authentication provider.

## Messaging
The ability to send emails built in Protean CMS and have users subscribe and unsubscribe as they register on the website. 

## Payment
The ability to take payment using a 3rd party gateway as part of the ecommerce process, check for ongoing payment authority, collect additional payments and issue refunds.

## Accounting
To import orders into a 3rd party system as they are placed.

## Streaming
To upload video files and stream them out as secured content managed within the CMS.

