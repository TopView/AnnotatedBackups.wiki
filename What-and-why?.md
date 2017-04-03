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