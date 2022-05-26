This document will detail the cypress testing elements for the left drawer.

## Left Drawer

### Storage API Login

**Test flow:**

1. Toggle the drawer open (toggle-drawer-btn)
2. Find the Storage API Login expansion item (drawer-storage-api-login-toggle-btn)
3. Enter a unique nickname (drawer-storage-api-login-nickname-fld)
4. Enter the default TachyonCMS Storage API address: `http://localhost:3333`  (drawer-storage-api-login-host-fld)
5. Enter `admin` as the API Login  (drawer-storage-api-login-user-fld)
6. Enter `TachyonCMS` as the password. (drawer-storage-api-login-password-fld)
7. Click "Submit" (drawer-storage-api-login-submit-btn)

**Expected:**

1. The drawer shows the chosen nickname
2. The main page has "Add Flow" available

### Electron Local Directory

This is only testable when choosing Electron as the browser.

**Test flow:**

1. Click on "Select a local directory" (drawer-open-local-directory-dialog)

**Expected:**

## Create New Flow

1. Toggle the new flow form in the drawer (drawer-toggle-new-flow-form).
2. Enter a unique flow name
3. Enter a unique flow title
3. Enter a flow note (something relative to the given test session is good)
4. Click "Open Flow" check box