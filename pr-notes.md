### **Title:**
feat: Auto-search matching entries in Autofill save/update registration mode

### **Description**
When registering or updating credentials via Android’s Autofill save banner, navigating to the correct entry to perform an update introduced friction. 

This PR implements an option to automatically search and display matching database entries when KeePassDX is launched in save/registration mode. 

When the Autofill save banner is clicked and the database is unlocked, the app will read the site's domain name or the calling application's ID and execute a temporary search query. If matching entries exist, they are presented immediately for a quick tap-to-update action. If no matching entries are found, the user can easily clear the search bar to browse or create a new entry manually.

### **Key Changes**
* **Settings & UI**:
  * Added the `autofill_registration_auto_search_key` preference key and a switch widget (**"Auto-search matching entries"**) under the "Save" category in the Autofill settings screen.
  * Added getter and import/export bindings for this setting in `PreferencesUtil.kt`.
* **Flow & Navigation Logic**:
  * Updated `GroupActivity.launchForRegistration()` to pass the user's preference state via `AUTO_SEARCH_KEY` instead of hardcoding it to `false`.
  * Updated `GroupActivity.onCreate()` to extract the search criteria from `registerInfo.searchInfo` when starting in registration mode, triggering the search result virtual group.

### **How to Test**
1. Navigate to **Settings -> Form filling -> Autofill settings**.
2. Verify that **"Auto-search matching entries"** is available under the "Save" category and is enabled by default.
3. Lock the database and perform a credential save/update action in a browser or another app.
4. Unlock the database via the Autofill banner and verify that matching entries for the site are displayed automatically.
5. Disable the setting and verify that the app opens directly to the root group without executing the search query.
