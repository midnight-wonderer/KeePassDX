### **Title:** 
[Feature Request] Automatically search for matching entries when registering/updating credentials via Autofill Save Banner

### **Is your feature request related to a problem? Please describe.**
When log in credentials are created or updated in another application, Android prompts the user to save/update the credentials to KeePassDX. 

Upon tapping the save prompt and unlocking the database, the user is redirected to `GroupActivity` at the root folder of the database. The user then has to manually search or browse through the group tree to see if they already have an existing entry for that website/app to update, or if they need to create a new one. This navigation adds significant friction to the password rotation/update flow.

### **Describe the solution you'd like**
When the app is launched in save/registration mode via the Autofill save callback, it should automatically extract the domain name or package name of the calling app and perform a search. 

* If matching entries are found, they should be displayed immediately so the user can easily select the appropriate entry to update in one click.
* If no matching entries are found, the user should be able to create a new entry (using the prepopulated credentials) or clear the search query to browse/save manually.
* The automatic search behavior should ideally be configurable via a toggle (e.g. "Auto-search matching entries") under the Autofill settings.

### **Describe alternatives you've considered**
Currently, users must manually type the name of the website in the search bar or drill down into groups every time they update a password, which is prone to navigation overhead.