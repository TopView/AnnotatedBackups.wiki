### What and why?

AnnotatedBackups an on-demand, "Save & Backup" snapshots tool for LibreOffice.
***


Fundamentally, there are two different backup approaches.  You should probably be using both.  The author has used both types, but prefers on-demand backups for development work.

* _Timed snapshots_ - Protect you when you forget to make checkpoints as you work towards step 1.
* _On demand snapshots_ - Capture things like when you finish an important edit and everything is working in step 1 of your project.

Each serves different purposes.  Neither is a replacement for the other.

* On demand backups are stateful.  In other words, they represent a given moment in time selected by the developer.  Often that moment is when either something is now working, like a button on a form.  But it might also be when something has just gotten messed up, and saving things in the broken state might help recover some of what might get lost before a now corrupted project is closed and recovery begins from an earlier backup.

* On demand backups can hold a comment to say how things were when the backup was made.  So a month from now if you're looking for when something mysteriously got broken, it is easier to sift through your many backups with some intelligence, other than just date and time.

* And if you have to save a system that is bad, you can note down what the nature of the trouble is.

LibreOffice already has a built in **timed** snapshot feature; see `Tools` `Options...` `Load/Save` `General` `Save` `Save AutoRecovery information every N minutes.`  _Also if you're looking for another timed backup option see this:
https://ask.libreoffice.org/en/question/75460/libo-515-on-debian-85-writer-close-without-asking-to-save-in-need-of-an-automatic-incremental-saving-function/_

***

### AnnotatedBackups on-demand, "Save & Backup"

![LibreOffice Menu Bar Icon](https://github.com/TopView/AnnotatedBackups/blob/master/Icons/AnnotatedBackups.gif)
* **One button** - Adds a "Save & Backup" button to your LibreOffice Standard Toolbars _(next to "Save-As")_.

* **Finally a clean and simple backup for Base!** - Backup up your *.odb front end, including any Embedded HSQLDB database's data.  If any forms are open, asks if it can close them, thus properly saving current edits.  _(It does NOT however, backup up "connected" data, like when using JDBC or ODBC to connect to MySQL, MariaDB, HSQLDB split, or the like.  You'll still need to backup those databases separately.)_

* **Also works with** - Calc, Draw, Impress, Math, and Writer.

* **Optional annotations** - Allows you to optionally add a short comment to your backup's filename to record exactly what your project's state was in at the time of the backup.  _(Contrast this to timed backups which snapshot random points in time, and thus capture random states.)_

* **Auto-purge** - Backups are time-stamped and can be limited to a fixed number of saved older versions (by setting iMaxCopies).

* **Undo stable** - Has no affect on the 'Undo' chain, except in Base where Forms are closed (after a confirmation prompt) to assure all data is saved before backup begins.

* **Relative path** - Backs up into either the current document's folder, or a subdirectory of it.  (Avoids conflicts caused by same named documents, in different folders, with absolute backup path).

* **Multi-format** - For experts: Each backup can be saved to several different Save-as or Export formats at the same time, e.g. your Calc document can get saved to both .ods and .xlsx at the same time.

* **Separate Settings file** - To make updating easier.


### Example 

If your current Writer (Text) document is named _MyTest.odt_, then each time you click the Save & Backup icon a
backup can be saved to both "_Backups/MyTest--2017-10-10_17:25:36 MyComment.odt_" and "_Backups/MyTest--2017-10-10_17:25:36 MyComment.doc_" (assuming a relative backup path, that both .otd and .doc are selected for Writer, and that you add "MyComment" to the backup filename when prompted.)

### Tested so far on:

* LibreOffice 5.2.5.1 on Linux (Debian Jessie 8.5)

---------

### Credits
Rewritten from earlier work named AutomaticBackup by [squenson's](https://forum.openoffice.org/en/forum/viewtopic.php?f=21&t=23531), extended by 
[ratslinger](https://ask.libreoffice.org/en/question/88856/suggeston-for-location-of-backup-files/?answer=89030#post-id-89030).  

To distinguish this new version I renamed it **AnnotatedBackup** but stuck with the original next sub-version number.

----------

Embarrassingly, the original release had 'Annotated' misspelled, lol, what a rough way to get started.  :-P


