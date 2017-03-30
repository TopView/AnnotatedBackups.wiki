Fundamentally, there are two very different backup approaches, and you should probably be using both.

* _Timed snapshots_ - Protect you when you forget to make checkpoints as you work towards step 1.
* _On demand snapshots_ - Capture things like when you finish an important edit and everything is working in step 1 of your project.

Each serves different purposes.  Neither is a replacement for the other.  

There's already a built in, timed snapshot feature in LibreOffice; see `Tools` `Options...` `Load/Save` `General` `Save` `Save AutoRecovery information every N minutes.`

This extension adds on-demand snapshots to your menus for Base.  (Future support was retracted for, but is hoped for Calc, Draw, Impress, and Writer.)

### Features
![LibreOffice Menu Bar Icon](https://github.com/TopView/AnnotatedBackups/blob/master/Icons/AnnotatedBackups.gif)
* **One button** - Adds a backup button to your LibreOffice Base menus _(next to "Save-As")_. 


* **Optional annotations** - Allows you to optionally add a short comment to your backup's filename to record exactly what your project's state was in at the time of the backup.  _(Contrast this to timed backups which snapshot random points in time, and thus capture random states.)_

* **Finally a backup for Base!** - Backup up your *.odb front end, including any Embedded HSQLDB database's data.  If any forms are open, asks if it can close them, thus properly saving current edits.  (It does NOT however, backup up "connected" data, like when using JDBC or ODBC to connect to MySQL, MariaDB, HSQLDB split, or the like.  You'll still need to backup those databases separately.)

* **Auto-purge** - Backups are time-stamped and can be limited to a fixed number of saved older versions (by setting iMaxCopies).

* **Flexible** - Backs up into either relative backup folders (relative to your project's current path) or into a common, shared, absolute-path based, folder.

Future support planned for Calc, Draw, Impress, & Writer:  Multi-format - Each backup can be saved to several different Save-as or Export formats at the same time, e.g. Calc gets saved to both .ods and .xlsx.

### Example 
[!! needs editing .. wait for possible bug fixes first]

If your current Writer (Text) document is named _MyTest.odt_, then each time you click the AnnotatedBackups icon a
backup can be saved to both "_Backups/MyTest--2017-10-10_17:25:36 MyComment.odt_" and "_Backups/MyTest--2017-10-10_17:25:36 MyComment.doc_" (assuming a relative backup path, that both .otd and .doc are selected for Writer, and that you add "MyComment" to the backup filename when prompted.)

### Installation and setup 
Download the zip file, unpack it, open it with a wide format text editor, and follow the instructions in it. Suggest using Kate (Linux) or Notepad++ (windows).

---------

### Credits
Rewritten from earlier work named AutomaticBackup by [squenson's](https://forum.openoffice.org/en/forum/viewtopic.php?f=21&t=23531), extended by 
[ratslinger](https://ask.libreoffice.org/en/question/88856/suggeston-for-location-of-backup-files/?answer=89030#post-id-89030).  

To distinguish this new version I renamed it **AnnotatedBackup** but stuck with the original next sub-version number.

----------

Embarrassingly, the original release had 'Annotated' misspelled, lol, what a rough way to get started.  :-P

