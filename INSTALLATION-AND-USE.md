To install this there are a number of important steps, please so follow along closely.  (In the future I hope to automate this by creating a LibreOffice Extension.)

#### 1) Create two new Modules for the code.  Open LibreOffice, then select:
  * Menu> Tools | Macros | Organize Macros | LibreOffice Basic...  
    ![(opens LibreOffice Basic Macros dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%201%20Library%20setup/LibreOffice%20Basic%20Macros.png)
    
    * Select: Organizer...  
      ![(opens LibreOffice Basic Macros Organizer dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%201%20Library%20setup/LibreOffice%20Basic%20Macro%20Organizer.png)

      * Select: My Macros > Standard  
        ![(opens New Module dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%201%20Library%20setup/New%20Module.png)
        * Click 'New...'.        For Name enter: "AnnotatedBackups"         and click OK.
        * Click 'New...' again.  For Name enter: "AnnotatedBackupsSettings" and click OK.

      * Close the Organizer.

#### 2) Paste the Basic code into the newly created libraries:
  * First select: AnnotatedBackups and click Edit  

      * Paste the entire text from
[here](https://github.com/TopView/AnnotatedBackups/blob/master/AnnotatedBackups.bas) 
into the large code window.

  * Next select: AnnotatedBackupsSettings and click Edit  

      * Paste the entire text from
[here](https://github.com/TopView/AnnotatedBackups/blob/master/AnnotatedBackupsSettings.bas) 
into the large code window.

#### 3) Setup:
  * First make sure the Object Catalog pane is open using this button.
  * Set 'sPath'
    * In the Object Catalog pain double click on GetsPath (under My Macros & Dialogs | Standard | AnnotatedBackupsSettings)
    * To the right you see: GETsPath = "AnnotatedBackups" 
    * You can change "AnnotatedBackups" to any path you like.
  * Set 'iMaxCopies'
    * In the Object Catalog pain double click on GetsPath (under My Macros & Dialogs | Standard | AnnotatedBackupsSettings)
    * To the right you see: GETiMaxCopies = 50 
    * You can change this to some number other than 50.
  * Close this dialog.


#### 4) Add a 'Save & Backup' tool item to each of the LibreOffice Stardard Bars (in: Base, Calc, etc.).  
* First [click here](https://github.com/TopView/AnnotatedBackups/blob/master/Icons/AnnotatedBackups.gif) to download the AnnotatedBackups.gif icon to your desktop or somewhere.
* Do the following similarly for each of: Base, Calc, Draw, Impress, Math, & Writer:
  * For Writer, Open or create a new text document with something like:
    Open Menu> File | New | Text Document  
  (opens LibreOffice Writer dialog with 'Untitled' document)

  * Menu> Tools | Customize...  
    (opens Customize dialog)

    * Select the 'Toolbars' tab (if it's not already selected)  
      * Set 'Toolbar' to "Standard" 
      * Under 'Toolbar Content' click the 'Add...' button  
        (opens Add Commands dialog)

    * Under Category select:  
      'LibreOffice Macros' > My Macros > Standard > AnnotatedBackups

    * Under Commands select:  
      "AnnotatedBackups" and and click the 'Add' button  
      (adds this to the menu in the already open Customize dialog)

    * Click Close  
      ('AnnotatedBackups' will have been added to your Toolbar Content)

      Use the up or down arrow buttons to move AnnotatedBackups just below 'Save As...'
      Click the 'Modify' pull down button and select 'Rename...'.  			(opens Rename Toolbar dialog)
      Rename AnnotatedBackups to 'Save & Backup'.
      Click the 'Modify' pull down button again and select 'Change Icon...' 	(opens Change Icon dialog)
      Click the 'Import...' button.
        In the file type pull down select the GIF file filter
        Then locate and open 'AnnotatedBackups.gif'
      Select the new icon, then click Ok.

      Click Ok

#### 5) Test it:
* When you first click the Save & Backup icon, you are likely to get a Save As file selection window.  
  This is because the new document you created called 'Untitled' has not yet been saved.  Possiblty rename it, and then save it someplace.

* Next you will get a "Backup Path/FileName   (iMaxCopies=N)" dialog.  
  If you wish, extend the default filename with a few words to say what this backup represents and then click Ok.  You can also just click Ok.

* By default your backup folder is the ./AnnotatedBackups/ subdirectory of your Document.  So you can look there for your newly created backup.

* After you have created a few backups, you will notice that any more than the iMaxLimit are purged, 
oldest first, so you always retain the iMaxCopies number of most recent backups.


