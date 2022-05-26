This document will detail the cypress testing elements for the left drawer.

## Left Drawer

### Storage API Login

**Test flow:**

1. Toggle the drawer open (toggle-drawer)
2. Find the Storage API Login expansion item (toggle-storage-api-login)
3. Enter a unique nickname
4. Enter the default TachyonCMS Storage API address: `http://localhost:3333`
5. Enter `admin` as the API Login
6. Enter `TachyonCMS` as the password.
7. Click "Submit" (storage-api-login-submit)

**Expected:**

1. The drawer shows the chosen nickname
2. The main page has "Add Flow" available

### Electron Local Directory

This is only testable when choosing Electron as the browser.

**Test flow:**

1. Click on "Select a local directory" (open_local_directory_dialog)

**Expected:**