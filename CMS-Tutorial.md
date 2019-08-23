# Pages
* [Registration](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#registration)
* [Login](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#login)
* [Content Creation](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#content-creation)
* [Content Finder](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#content-finder)
* [Module Creation](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#module-creation)
* [Module Index](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#module-index)
* [Deletion](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#deletion)
* [Reports](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#reports)
* [Approve/Deny](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#Approve-Deny)
## Registration
Once all these fields have been filled out, clicking submit will add the user to the system.
### Fields
* First Name
* Last Name
* Email 
  * which will be used to log in the user
*Password
  * which is encrypted on its way to the database
* Apply for QC
  *which will save the user with QC permissions (To be changed at a later date)

## Login
* After inputting the email and password of the account you want to enter, clicking submit will log the user in.

## Content Creation
Must be logged in to access. Once all of these fields have been filled out, clicking submit will add the repository for CMS to manage.
### Fields
* Title
  * The name of the repository
* URL
  * The URL to link the repository to CMS
* Subjects
  * What the Subject of the repository pertains to.
* Description
  * A short description about your repository
* Radio Buttons:
  * Code
  * Document
  * Powerpoint
  * All

## Content Finder
Once you've applied the appropriate fields, clicking find content should return the repositories specified by your fields.
### Fields
* Title
  * The name of a repository
* Radio Buttons:
  * Look for repositories that specifically contain
   * Flag
   * Code
   * Document
   * Powerpoint
* Subjects
 * What subjects you wish to look for.

## Module Creation
Must be logged in to access. Clicking on the create module button will create the module within CMS.
### Fields
* Subject
  * The name of the subject you wish to create.

## Module Index
This page shows an index of all the modules within CMS. Clicking on a module shows all the repositories associated with the module. If the module has no content associated with it, a red flag will be displayed.

## Deletion
Modules and Content can be deleted after creation using the trashcan icons next to the module or content.
### Module Deletion
* Navigate to the Module Index page using the navigation bar.
  * Select the trashcan icon on the far right side of the displayed modules.
  * Confirm deletion on Toaster pop-ups which will appear once trashcan icon has been clicked. For more information see the [ngx-toastr README](https://github.com/scttcper/ngx-toastr/blob/master/README.md)
* Navigate to the Content Finder Page
  * Search for content with a module(s) [see [Content Finder](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#content-finder) for more details]
  * Select the trashcan icon of an associated module on the right side of the displayed content
  * Confirm deletion on Toaster pop-ups which will appear once trashcan icon has been clicked. For more information see the [ngx-toastr README](https://github.com/scttcper/ngx-toastr/blob/master/README.md)
### Content Deletion
* Navigate to the Module Finder Page
  * Select a module from the list of those available and displayed
  * Select the trashcan icon on the far right side of the displayed content within an expanded module
  * Confirm deletion on Toaster pop-ups which will appear once trashcan icon has been clicked. For more information see the [ngx-toastr README](https://github.com/scttcper/ngx-toastr/blob/master/README.md)
* Navigate to the Content Finder Page
  * Search for content with a module(s) [see [Content Finder](https://github.com/revaturelabs/cms-meta/wiki/CMS-Tutorial#content-finder) for more details]
  * Select the trashcan icon on the left side of the displayed content
  * Confirm deletion on Toaster pop-ups which will appear once trashcan icon has been clicked. For more information see the [ngx-toastr README](https://github.com/scttcper/ngx-toastr/blob/master/README.md)

## Reports
This purpose of this page is to show stats about the content that currently exists and is tracked by CMS. This page also  answers the following questions: 

* How many code examples
* How many lecture notes
* How many different modules
* Average amount of resources per module
* Time graph of total content (contributions) - this will just be for sum of all content

## Approve-Deny
Only QC users can access this page. It will show all the content in the database. It is filterable by its status (APPROVED/DENIED/PENDING). The user can approve or deny any piece of content and it will update in the database.