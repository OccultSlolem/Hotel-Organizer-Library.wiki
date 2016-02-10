# Installation

_Note: This page assumes you have some rudimentary knowledge of the Python coding language_

To use this, after you install it (simply download the .py file from this website). From there, create a new python file (end it with .py, for example Uber.py) in the same directory you installed hotelOrganizer.py in, and in it type in the following:

`import hotelOrganizer`

Keep in mind, that if you wish to use this library without always putting hotelOrganizer._command_ in, you can type this:

`import * from hotelOrganizer`

# Adding a guest

`hotelOrganizer.addGuest("Item 1",Item 2)`

Keep in mind that if you used `import * from hotelOrganizer` , you do not have to put hotelOrganizer. before the command. Instead, you can just use it like this

`addGuest("Item",item)`

In Item 1, you put in the name of the guest to add. In item 2, you put in his/her name. The room number MUST be an integer, no words. 

# Removing a guest

`hotelOrganizer.guestRemove("Guest")`

or, if you used `import * from hotelOrganizer` -

`guestRemove("Guest")`

Simply replace "Guest" with the guest you wish to remove. Keep in mind that if the guest is misspelled or does not exist, nothing will happen.

# Printing the guestlist

Simple!

`hotelOrganizer.guestList()`

or, if you used `import * from hotelOrganizer` -

`guestList()`

See! Not that hard!