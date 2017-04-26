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

  * g) Then back in the BASIC editor, double click **Standard** on the left _twice_.  This should refresh it's list of children (Modules).  Now you should see a new AnnotatedBackupsSettings module listed.

      ![](https://github.com/TopView/AnnotatedBackups/blob/master/Screenshots/Step%202%20Code%20installation/Showing-new-settings-module.png)