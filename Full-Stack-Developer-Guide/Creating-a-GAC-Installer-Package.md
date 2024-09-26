# ProteanCMS Installer Guide

This guide outlines the steps to update and install the latest version of the ProteanCMS using the Wix Installer add-on for Visual Studio. Follow each step carefully to ensure a smooth installation process.

---

## Step 1: Install the Wix Installer Add-on

Before proceeding, ensure that the Wix Installer add-on is installed in Visual Studio:

[Download Wix Installer Add-on](https://wixtoolset.org/)

---

## Step 2: Verify Latest Build and Test New Features

Ensure the development team has committed the latest stable build and tested all new features locally.

1. Open the `ProteanCMS/ProteanCMSInstaller.sln` solution in Visual Studio.
2. Pull the latest changes from GIT.
3. Open the V5Demo or ProteanCMS project locally to ensure the project builds and everything functions as expected.

---

## Step 3: Update Version Numbers

Update the version numbers to `6.0.X.0` (where `X` is the new version) in the following files:

- **Protean.Providers.Messaging.CampaignMonitor**:  
  Go to `Properties Pages` > `Assembly Information`. (This usually contains the new version already as it does not auto-increment.)
  
- **Protean.Tools**:  
  Go to `Properties Pages` > `Assembly Information`.
  
- **Protean.Tools.Csharp**:  
  Go to `Properties Pages` > `Assembly Information`.
  
- **ProteanCMS**:  
  Go to `Properties Pages` > `Assembly Information`.
  
- **ProteanCMS.Installer**:  
  Open `Product.wsx`.
  
- **ProteanCMS.Installer.Actions**:  
  Open `CustomAction.vb`.

There should be six files updated. Ensure all changes are saved.

---

## Step 4: Build the Solution

1. Switch from **Debug** mode to **Release** mode.
2. Right-click the solution in Visual Studio and select **Build Solution**.
3. Verify that the build completes without errors. You should see six successful builds, as six files have been changed.

Note: **AppStart** and **ReplaceProvider** do not need to be changed.

---

## Step 5: Run the Installer Locally

Navigate to the installer path:

```
D:\HostingSpaces\DevOpsGit\GACInstaller\bin\Release
```

Check the version number is updated in:

```
C:\Windows\Microsoft.NET\assembly\GAC_MSIL\ProteanCMS
```

Run a local site and verify the version number is correct:

```html
<meta name="generator" content="ProteanCMS, Version=6.0.22.0, Culture=neutral, PublicKeyToken=0e5e11efc3341916">
```

---

## Step 6: Debugging and Preparing for Live

The installer should override all earlier version numbers in local projects. For debugging, you will need a version later than the installer version.

If everything is functioning as expected, proceed to install on live.

---

## Step 7: Commit and Push Changes

1. Commit and push the updated solution to GIT.
2. Upload the installer via FTP to the server.
3. Run the installer on the server.
4. Check that the version of `Newtonsoft.Json` in the machine’s `.config` file is `8.0.0.0`.

Note: You may need to copy the latest ProteanCMS files to the server if required.

---

- [Back to Full Stack Developer Guide](/Full-Stack-Developer-Guide)

---
