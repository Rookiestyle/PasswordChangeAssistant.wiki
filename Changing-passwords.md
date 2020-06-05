PasswordChangeAssistant integrates into the edit entry form and additionally provides a standalone form that can be accessed by the entry's context menu.
It does **not** automatically fill in and submit all the various 'change password' forms.

Usage instructions are slightly different depending on whether you are working inside the *Edit entry* form or whether you're using the standalone form.

Step | Entry form | Standalone form
-----|-----|-----
Generate new password | Manual step | Automated step, can be overwritten manually<br /> PasswordChangeAssistant proposes a new password based on the current password/last used password profile
Auto-Type / Copy old password | Context menu of PCA button<sup>1</sup> | Buttons underneath the password box<sup>2</sup>
Auto-Type / Copy new password | Context menu of PCA button<sup>1</sup> | Buttons underneath the password box<sup>2</sup>
Auto-Type password change sequence | N/A | Possible. If the default sequences don't match, you can define additional ones<sup>2</sup>

You can repeat these steps as often as required and can save your changes once everything is done.  
There is no risk anymore to save a new password that might not be accepted by the target site or to 'pollute' the entry's history.  

As an additional shortcut, you can define a 2nd URL to directly access the 'Change password' page.  
As an example, you can set the entry's URL to `https://github.com` whereas this URL can be set to `https://github.com/settings/security`.

![Entry form integration](https://github.com/rookiestyle/passwordchangeassistant/blob/master/images/PasswordChangeAssistant%20-%20entry%20form.png)  
Image 1: Auto-Type/Copy old or new password isnide the *Edit entry* form

![Standalone form](https://github.com/rookiestyle/passwordchangeassistant/blob/master/images/PasswordChangeAssistant%20-%20standalone%20form.png)  
Image 2: PasswordChangeAssistant's standalone form