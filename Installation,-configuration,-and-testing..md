To install this there are a number of important steps, so please follow along closely.


***
#### 1) Create two new Modules for the code.  Open LibreOffice, then select:
  * Menu> Tools | Macros | Organize Macros | LibreOffice Basic...  

    ![(opens LibreOffice Basic Macros dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%201%20Library%20setup/LibreOffice%20Basic%20Macros.png)
    

    * Select: Organizer...  

      ![(opens LibreOffice Basic Macros Organizer dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%201%20Library%20setup/LibreOffice%20Basic%20Macro%20Organizer.png)

      * Select: My Macros > Standard  

        ![(opens New Module dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%201%20Library%20setup/New%20Module.png)

        * Click 'New...'.        For Name enter: "AnnotatedBackups"         and click OK.
        * Click 'New...' again.  For Name enter: "AnnotatedBackupsSettings" and click OK.

      * Double check.  

        ![Should look like this](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%201%20Library%20setup/LibreOffice%20Basic%20Macro%20Organizer%20finished.png)
      * Close the Organizer.


***
#### 2) Paste the Basic code into the newly created modules:
  * a) Make sure the Object Catalog pane is open, using this button:  

    ![Object pane opening button](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%202%20Code%20installation/Object%20Catalog%20toggle.png)

  * b) Select: AnnotatedBackups and click Edit  

    ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%202%20Code%20installation/My%20Macros%20%26%20Dialogs.Standard%20-%20LibreOffice%20Basic%20AnnotatedBackups.png)

      * Paste the entire text from [AnnotatedBackups.bas](https://github.com/TopView/AnnotatedBackups/blob/master/AnnotatedBackups.bas) into the large code window.

  * c) Should look like this when done:  

    ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%202%20Code%20installation/My%20Macros%20%26%20Dialogs.Standard%20-%20LibreOffice%20Basic%20AnnotatedBackups%20complete.png)

  * d) Next run it once to generate the settings file.  Click somewhere near "' --- NAME AND PURPOSE -----...", then click the Run BASIC icon.

      ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%202%20Code%20installation/Run-BASIC.png)

  * e) Click OK here:

        ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%202%20Code%20installation/A-settings-module-was-just-installed.png)

  * f) Click OK again here:

        ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%202%20Code%20installation/Optional-filename-annotation.png)

  * g) Then back in the BASIC editor, double click **Standard** on the left _twice_ (this should refresh it's list of children (Modules).  Now you should see a new AnnotatedBackupsSettings module listed.

      ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%202%20Code%20installation/Showing-new-settings-module.png)


***
#### 3) Setup:
  * a) Set 'GETsPath' - This is the relative path from your document's location to your backups.  
    * In the Object Catalog pain double click on GetsPath (under My Macros & Dialogs | Standard | AnnotatedBackupsSettings)

      ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%203%20Code%20Setup/Object%20Catalog%20-%20Jump%20to%20GETsPath.png)

    * To the right you see: GETsPath = "AnnotatedBackups" 

      ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%203%20Code%20Setup/Set%20GETiMaxCopies%20%26%20GETsPath.png)

    * You can change "AnnotatedBackups" to any path you like.  You can also set it to "" (empty string) to put the backups in the same folder as your document.  

      **Windows:** Make sure this is a valid subdirectory name, i.e. to help get you started, don't use these illegal letters:  \ : * ? " < > | .  There are also some other names with legal letters that are illegal so you've been warned.  (For backward comparability a leading slash is ignored.)

  * b) Similarly set 'GET iMaxCopies' - this is the maximum number of backups saved of any one document.  
    * In the Object Catalog pain double click on GETiMaxCopies (under My Macros & Dialogs | Standard | AnnotatedBackupsSettings)  

      ![configuring iMaxCopies](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%203%20Code%20Setup/Object%20Catalog%20-%20Jump%20to%20GETiMaxCopies.png)

    * To the right you see: GETiMaxCopies = 50
    * You can change this to some number other than 50.  0=no maximum.

  * c) Advanced: Set 'GETsB' - With each backup request multiple backups can be done in a variety of file types.  
     * Find the array:  

    ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%203%20Code%20Setup/Object%20Catalog%20-%20Jump%20to%20GETsB.png)  

    * Enter the world BACKUP in lines in the array sB() to select alternative formats to save into.  

    ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%203%20Code%20Setup/Setup%20GETsB.png)

  * d) Close this dialog.


***

#### 4) Add a 'Save & Backup' tool item to each of the LibreOffice Stardard Bars (in: Base, Calc, etc.).  

* a) First [click here](https://github.com/TopView/AnnotatedBackups/blob/master/Icons/AnnotatedBackups.gif) to download the AnnotatedBackups.gif icon to your desktop or somewhere.

* b) Do the following similarly for each of: Base, Calc, Draw, Impress, Math, & Writer:

  * b1) For Writer, Open or create a new text document with something like:
    Open Menu> File | New | Text Document

  * b2) Then select Menu> Tools | Customize...  

    ![(opens Customize dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%204%20Menu%20setup/Customize.png)

    * b2.1) Select the 'Toolbars' tab (if it's not already selected)  
    
    * b2.2) Set 'Toolbar' to "Standard" (this puts the new menu button in your main icon tool bar).

    * b2.3) Tip: in the 'Toolbar Content' / 'Commands' sub-window, if you select the "Save As..." item before proceeding new item will be inserted directly underneath "Save As...", which is a good location for your new "Save & Backup" tool.  You can also reposition it later with the up and down arrows.
    
    * b2.4) Set 'Save In' to "LibreOffice Basic" (this installed the tool for all of your Writer documents).  

    * b2.5) Add a new menu tool.  Click the 'Add...' button.  

      ![(opens Add Commands dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%204%20Menu%20setup/Add%20Commands.png)


      * Under Category select:  
        'LibreOffice Macros' > My Macros > Standard > AnnotatedBackups

      * Under Commands select:  
        "AnnotatedBackups" and and click the 'Add' button  
        (adds this to the menu in the already open Customize dialog)

      * Click Close  
        ('AnnotatedBackups' will have been added to your Toolbar Content)


    * b2.6) Set the Tool Tip (name).  Select the new AnnotatedBackups entry and click the 'Modify' 'Rename...'.  			

      ![(opens Rename Toolbar dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%204%20Menu%20setup/Rename%20Toolbar.png)

      * Rename AnnotatedBackups Tool Tip to '**Save & Backup**'.  


    * b2.7) Click the 'Modify' pull down button again and select 'Change Icon...'  

      ![(opens Change Icon dialog)](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%204%20Menu%20setup/Change%20Icon.png)

        Click the 'Import...' button.  
        In the file type pull down select the GIF file filter  
        Then locate and open 'AnnotatedBackups.gif'  
      Select the new icon, then click Ok.


  * b3) If still necessary, use the up or down arrow buttons to move AnnotatedBackups just below 'Save As...'

  * b4) Verify your new menu looks like this showing the new button with a '**Save & Backup**' tool tip when you hover over it:  

    ![showing 'Save and Backup' button tool tip](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%204%20Menu%20setup/Untitled%201%20-%20LibreOffice%20Writer%20-%20Showing%20new%20Save%20%26%20Backup%20tool%20button.png)\
    
 
  * b5) When done Click Ok

* c) Now repeat this process for each of these other LibreOffice modules: Base, Calc, Draw, Impress, and Math.

***

#### 5) Test it:

* When you first click the Save & Backup icon, you are likely to get a Save As file selection request.  
  This is because the new document you created called 'Untitled', has not yet been saved.  Possibly rename it, and then save it someplace.

* Next you will get a "Backup Path/FileName   (iMaxCopies=50)" dialog.  

  If you wish, extend the default filename with a few words to say what this backup represents and then click Ok.  You can also just click Ok.

* By default your backup folder is the ./AnnotatedBackups/ subdirectory of your Document.  So you can look there for your newly created backup.

* After you have created a few backups, you will notice that any more than the iMaxLimit are purged, 
oldest first, so you always retain the iMaxCopies number of most recent backups.