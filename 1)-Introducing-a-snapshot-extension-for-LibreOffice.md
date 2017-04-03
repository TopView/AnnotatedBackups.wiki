### What and why?

AnnotatedBackups an on-demand, "Save & Backup" snapshots tool for LibreOffice.
***


Fundamentally, there are two different backup approaches.  You should probably be using both:

* _Timed snapshots_ - Protect you when you forget to make checkpoints as you work towards step 1.
* _On demand snapshots_ - Capture things like when you finish an important edit and everything is working in step 1 of your project.

Each serves different purposes.  Neither is a replacement for the other.  


LibreOffice already has a built in **timed** snapshot feature; see `Tools` `Options...` `Load/Save` `General` `Save` `Save AutoRecovery information every N minutes.`

***

### AnnotatedBackups on-demand, "Save & Backup" features

![LibreOffice Menu Bar Icon](https://github.com/TopView/AnnotatedBackups/blob/master/Icons/AnnotatedBackups.gif)
* **One button** - Adds a "Save & Backup" button to your LibreOffice Standard Toolbars _(next to "Save-As")_.

* **Works with** - Base, Calc, Draw, Impress, Math, and Writer. (Does not backup non-embedded, connected databases like MariaDB.)

* **Optional annotations** - Allows you to optionally add a short comment to your backup's filename to record exactly what your project's state was in at the time of the backup.  _(Contrast this to timed backups which snapshot random points in time, and thus capture random states.)_

* **Auto-purge** - Backups are time-stamped and can be limited to a fixed number of saved older versions (by setting iMaxCopies).

* **Finally a clean and simple backup for Base!** - Backup up your *.odb front end, including any Embedded HSQLDB database's data.  If any forms are open, asks if it can close them, thus properly saving current edits.  _(It does NOT however, backup up "connected" data, like when using JDBC or ODBC to connect to MySQL, MariaDB, HSQLDB split, or the like.  You'll still need to backup those databases separately.)_

* **Relative path** - Backs up into either the current document's folder, or a subdirectory of it.  (Avoids conflicts caused by same named documents, in different folders, with absolute backup path).

* **Multi-format** - For experts: Each backup can be saved to several different Save-as or Export formats at the same time, e.g. your Calc document can get saved to both .ods and .xlsx at the same time.

* **Separate Settings file** - To make updating easier.


### Example 

If your current Writer (Text) document is named _MyTest.odt_, then each time you click the Save & Backup icon a
backup can be saved to both "_Backups/MyTest--2017-10-10_17:25:36 MyComment.odt_" and "_Backups/MyTest--2017-10-10_17:25:36 MyComment.doc_" (assuming a relative backup path, that both .otd and .doc are selected for Writer, and that you add "MyComment" to the backup filename when prompted.)

---------

### Credits
Rewritten from earlier work named AutomaticBackup by [squenson's](https://forum.openoffice.org/en/forum/viewtopic.php?f=21&t=23531), extended by 
[ratslinger](https://ask.libreoffice.org/en/question/88856/suggeston-for-location-of-backup-files/?answer=89030#post-id-89030).  

To distinguish this new version I renamed it **AnnotatedBackup** but stuck with the original next sub-version number.

----------

Embarrassingly, the original release had 'Annotated' misspelled, lol, what a rough way to get started.  :-P


