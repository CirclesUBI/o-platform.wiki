- [CirclesUBI Translation Tool](#circlesubi-translation-tool)
  - [What is it?](#what-is-it)
  - [Where is it2?](#where-is-it2)
  - [How to get Access](#how-to-get-access)
  - [How to use the Translation Tool](#how-to-use-the-translation-tool)
- [How do my changes get into the App?](#how-do-my-changes-get-into-the-app)
- [What if i have a critical translation that needs to go to the live app ASAP?](#what-if-i-have-a-critical-translation-that-needs-to-go-to-the-live-app-asap)
- [Help! something is not working..](#help-something-is-not-working)

## CirclesUBI Translation Tool

### What is it?

We use a Translation Tool called 'Weblate' in order to translate all the static text (We call them Strings) on the CirclesUBI App.

In this tool you can search for Text of the Strings or their internal identifier and Change the Text for the Languages we have installed. Currently this is: en(English), id(Indonesian)

### Where is it2?

https://translations.circlesubi.id/

### How to get Access

First of all you need an Account on https://translations.circlesubi.id.

1. Go to https://translations.circlesubi.id/
2. In the top right corner click on 'Register'
3. Follow the Instructions and Register yourself
4. Talk to the Tech Team to have them get your new Account the proper permissions.

### How to use the Translation Tool

1. When you are Logged into https://translations.circlesubi.id, by clicking on 'Dashboard' you will see the O-Platform/dev Project. Click on 'dev':

  
<img width="994" alt="1clickondev" src="https://user-images.githubusercontent.com/40859/228216762-c390dfb0-da64-478f-8cea-14af698277c9.png">


***


2. On the next screen you can use the Search function to search for a String by entering the Text that is currently set to it:

<img width="1027" alt="2usesearch" src="https://user-images.githubusercontent.com/40859/228216833-8d0bae10-e98e-4446-bca0-8b7a1daba3ed.png">

***


<img width="1167" alt="3Entersearch" src="https://user-images.githubusercontent.com/40859/228216851-d2b4da54-c889-497e-ae09-88c506b7f427.png">


***


3. Then you reach the Edit Page for this particular String. Here you can:

   1. Enter the desired Text
   2. Save your changes
   3. click on 'other languages' and by then clicking on the string go to the Edit Page for this string's other translations.
   4. Search for another String

   
<img width="1365" alt="4translateandmore" src="https://user-images.githubusercontent.com/40859/228216897-3788c5a6-50de-4ad7-ab55-c9b0a1e7d18e.png">


***


## How do my changes get into the App?

The Translation Tool automatically 'sends' the changes to the App a little while after you click 'save'.

Due to Caching and some internal network operations, it could take up to 5 Minutes for your changes to show up.

THE CHANGES WILL ONLY REFLECT AUTOMATICALLY ON dev.circlesubi.id AND ON next.circlesubi.id

On the Live App (https://circlesubi.id) The Translations will only be available after a Release which happens Weekly.

## What if i have a critical translation that needs to go to the live app ASAP?

If you have a String change that needs to go live Sooner than the next, planned release, please contact Manu to open a Ticket to the Dev team for a impromptu PATCH Release to production.

## Help! something is not working..

If you have any problems with the translation tool, please contact Manu who can either help you or relay the issue to the Tech Team.
