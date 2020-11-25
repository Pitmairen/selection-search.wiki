# Selection Search Privacy Policy

This privacy policy describes what kind of data the extension has access to
when an user is using the extension, and what data that is stored by the 
extension.


## Data and information accessible by the extension

One of the main features of the extension is a popup menu that opens next to 
selected text in the webpage, and allows the user to open the selection in various 
user defined search engines.

The way this is implementes is by inserting a small piece of code into the web page, 
which creates the popup menu when the user selects some text and activates the menu. 
The same piece of code is inserted into every web page that the user visits. 

There is currently no other way to create the popup menu than to inserting this 
code into each page.

A piece of code that is inserted into a web page can do almost anything, this
means that it can potentially read and access almost any information and text
that is displayed in a web page.

Letting an extension insert code into a web page can be dangerous, a malicious 
extension can potentially use this to steal information from the web sites 
an user is visiting.

Selection Search needs to insert code into the page to work. Because of this 
any user of the extension must accept this risk and have faith in that the 
developers of the extension will not abuse the trust of its users.

The only data that Selection Search accesses in the web pages is the currently 
selected text in the page. This is only used to add the selection to the search 
engine that the user selects. 

The only exception to this is if a special advanced feature is used, which allows
some part of the URL of the current page to also be included in the text passed
to the search engines. This is fully controlled by the user, and it is only 
included if the user explicitly wants it to be included.

Selection search is fully open source, the source code is publicly available 
and anyone can view the source code. Anyone with some knownledge of programming 
can view the source code and verify that the extension does not do anything other
then what it is supposed to do.

The source code is available at the following link:

https://github.com/Pitmairen/selection-search


## Data stored by the extension

The extension does not collect or store any personal information about the 
users of the extension. 

The only data that is stored are the settings that is used to configure the 
extension's functionality. This is configured through the extension's options 
page.

This includes the following data:

- The list of search engine urls that the user adds to the extension
- A list of icon urls that the user may add to include custom icons in the popup menu
- A list of urls that the user can input into the Blacklist / Whitelist to
  prevent the extension from loading on these sites.
- Any custom CSS styling code used to change the look of the popup menu
- Boolean values to enable/disable certain features of the extension

An optional feature of the extension that can be enabled is to sort the 
search engines by usage. When this feature is enabled the number of clicks
on each configured search engine are also stored. This is used to sort 
the search engines by click count.


## Where the data is stored

The settings are stored using the web browser's standard storage mechanism 
that is provided by the web browser for extensions to store data.

Excacly where the data is stored will depend on your web browser vendor and
version, but generally the data is stored on you local hard drive. Please consult 
you browser vendor's documentation to learn excacly where the data is stored.

The extension also has a optional synchronization feature that can be used to 
synchronize the stored settings accross multiple browsers. Like the default 
store for the settings, this feature also uses the standard sync storage mechanism 
provided by the web browser. This feature may or may not be availabe in all browser 
versions.

Excacly how the browser implements the syncronization will depend on your web browser vendor
and version. Please consult you browser's documentation to learn excacly how 
the data browser synchronizes data between browsers.

The data that is synchronized is the excact same data as listed above.
