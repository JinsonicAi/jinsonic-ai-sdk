# AIBOX Workbench User Guide

[简体中文](../../zh/workbench/index.md) · [Device Onboarding](../device-onboarding.md) · [Web User Manual](../user-manual/index.md) · [Cloud Management Platform](../cloud-platform/index.md)

AIBOX Workbench lets you monitor multiple devices from one computer. Each device captures video, runs analytics and makes recordings. You can minimize Workbench during a shift. Closing the main window ends local synchronization and previews. Tasks already running on the devices continue.

The installation steps use **version 1.0.7**. Follow the example to connect two devices called East Gate and Warehouse, group their channels and find a recording that covers an alarm. The screenshots show Workbench 1.0.5 with sample data. Click any image to inspect the **3840 × 2160** original. Use your own device addresses, accounts and certificate fingerprints.

| Goal | Start here |
| --- | --- |
| Set up a workstation or check the version | [Choose a package](#install) · [Create accounts](#accounts) · [Connect a device](#connect) |
| Open a task without signing in again | [Device web login](#login) · [Return to Workbench](#tasks) |
| Monitor a shift | [Group tasks](#groups) · [Watch live video](#live) · [Review alarms](#alarms) · [Find recordings](#recordings) |
| Change an address, upgrade or diagnose a problem | [Reconnect and back up](#maintenance) · [Troubleshooting](#help) |

## 1. Install Workbench and check the version { #install }

Choose the package for your computer's operating system and processor. Before upgrading, [back up the workstation](#maintenance) and make sure the previous application has exited.

| Computer | Package for 1.0.7 | Install and launch |
| --- | --- | --- |
| Windows x64 | `AIBOX-Workbench-1.0.7-Windows-x64-Setup.exe` | Run the installer for the current user, then use the desktop or Start menu shortcut. |
| macOS with Apple silicon | `AIBOX-Workbench-1.0.7-macOS-arm64.dmg` | Double-click the disk image, drag **AIBOX Workbench.app** to **Applications**, eject the image and launch the app from Applications. |
| Linux x64 (Debian / Ubuntu) | `AIBOX-Workbench-1.0.7-Linux-x64.deb` | Run the command below in the directory containing the package. Open Workbench from the applications menu or run `aibox-workbench`. |

```sh
sudo apt install ./AIBOX-Workbench-1.0.7-Linux-x64.deb
```

Look for `v1.0.7` in the window title and on the sign-in screen. After signing in, select the user icon at the top right. The version appears at the top of **Account management** for administrators and **My account** for operators. Launching Workbench a second time brings the existing window forward. If the version is older than expected, quit the running instance and open the new installation.

## 2. Create local accounts and assign roles { #accounts }

1. On first launch, select your language, enter a username, enter the same password twice and select **Create administrator**. Usernames are case-insensitive and contain 1–32 characters. Start with a letter or digit. Dots, underscores and hyphens are allowed. Passwords must contain at least eight characters.
2. If you are upgrading from a release with a single passphrase, enter the **Previous workspace passphrase** once to retain your devices, groups and history.
3. As an administrator, select the user icon → **Add user**. Give each person on shift an operator account. Consider setting up a second administrator for recovery. If all administrators forget their passwords, there is no default password or unauthenticated reset.

[![First launch showing the version and fields for the first local administrator](../../assets/workbench/en-setup-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-setup-4k.png)

| Action | Operator | Administrator |
| --- | --- | --- |
| Filter devices, organize groups, watch live video, play and download recordings | Yes | Yes |
| Review alarms, mark them read and change your own password | Yes | Yes |
| Clear local alarms, start or stop tasks, add devices and open device consoles | No | Yes |
| Add users, remove other users and reset their passwords | No | Yes |
| Delete recordings from a device | No | Requires the device's `media.manage` permission |

[![Account management showing the application version, user roles and password controls](../../assets/workbench/en-accounts-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-accounts-4k.png)

One account is signed in at a time. Users of this workstation share devices, groups, history and alarm read status. Save any edits before changing your own password or signing out. Both actions close previews and device windows.

## 3. Find and connect your first device { #connect }

Have the device's HTTPS address and port ready, along with a device web account or existing OpenAPI credentials. For a new device, follow [Device Onboarding](../device-onboarding.md) to check network access and verify that you can open its web console.

### 3.1 Choose a device

1. Select **+** at the top right or go to **Devices → Add device**. Workbench searches the LAN through IPv4 interfaces that allow broadcasts.
2. Match the model and IP address, then choose **Select** on the correct row. Across subnets, VLANs or port mappings, choose **Add manually** and enter a reachable IP address or hostname with the actual port, such as `192.0.2.10:8099`.
3. Pick a recognizable name such as East Gate. If two devices have the same name, Workbench adds an address or identifier. Check the source before acting.

[![LAN discovery showing two models and IP addresses, with Add manually at the bottom right](../../assets/workbench/en-discovery-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-discovery-4k.png)

### 3.2 Verify the certificate and grant access

1. After entering an address manually, select **Check certificate**. For a private certificate, compare the full SHA-256 fingerprint with a copy obtained independently from the device administrator. Check the expiry date before confirming. If the fingerprint differs or the certificate has expired, stop and contact the administrator.
2. Choose **Device account** and enter the credentials you normally use for that device's web console. Select **Encrypt and save this login for automatic device sign-in** to go directly to the editor when you double-click a task.
3. If you already have an OpenAPI client, you can instead choose **Existing OpenAPI credentials** and enter its Client ID and Client Secret. To enable automatic web sign-in, add a web account as described in [section 4](#login).
4. Viewing and downloading recordings need no deletion permission. Select **Allow workbench admins to delete recordings on this device** only if the team is responsible for deleting files. Choose **Connect**.

[![East Gate certificate fingerprint, authentication method and separate settings for sign-in and recording deletion](../../assets/workbench/en-connect-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-connect-4k.png)

A new device account connection normally grants `device.read`, `task.read`, `task.execute`, `alarm.read` and `media.read`. For an existing client, check the permissions needed for your workflow in the [OpenAPI Integration Protocol](../reference/openapi-protocol.md). Upgrading Workbench leaves existing grants unchanged.

### 3.3 Check the connection

Open **Devices**. Verify that East Gate is **Online** and **Last sync** is advancing. Select **Filter tasks** and check the device name at the bottom of each card. Add Warehouse and switch back to **All devices**. With both devices online the counter should show **2/2**. If a device has no tasks, [create one in its console](#tasks).

[![Two online devices with controls to reconnect, configure web login, filter tasks and open the console](../../assets/workbench/en-devices-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-devices-4k.png)

## 4. Set up automatic device sign-in { #login }

Your **Workbench account** signs you in on this computer. A **device web account** opens the console on a particular device. Synchronization access lets Workbench list tasks. Automatic console sign-in also requires saved web credentials for the current administrator and device.

1. Sign in as a Workbench administrator. Open **Devices** and select the **key icon** on the device row.
2. In **Device web login**, confirm the name and IP address. Enter the device web username and password and select **Save and open**.
3. Return to the task list and double-click a task for that device. When automatic sign-in succeeds, the device window appears once the home page or requested editor is ready. If credentials are missing, the password is rejected, additional verification is required or sign-in times out, follow the prompts on the device page.

[![Device web login dialog with the selected device name and address above the credential fields](../../assets/workbench/en-login-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-login-4k.png)

Saved credentials are tied to the current Workbench administrator, device, address and certificate fingerprint. Use the key icon to update a changed device password. After a Workbench password change or reset, configure automatic sign-in again. To disable it, choose **Forget login** and close any previously signed-in device window to end that session.

## 5. Inspect a task, edit it and return { #tasks }

Start with **All devices** at the top right to select a device scope. Use the magnifying glass to search by device, task or group name. The device filter also applies to alarm notifications, recordings and preview channels. Other devices continue to synchronize. Returning to all devices does not replay older pop-ups.

| Action on the task page | Result |
| --- | --- |
| Click a task card once | Expand its input, analytics and output diagram. Click again to collapse. |
| Double-click a task, including a group member, as an administrator | Open that task in the source device's editor. |
| Select the eye or bell | Open a floating preview or review alarms for that task. |
| Select **Add Task** as an administrator | Choose the destination device, then configure and save the task in its console. |
| Select the start or stop control | Send a command to the device. Wait for the card status to update. |

[![Priority areas group beside the expanded Perimeter task with preview and edit controls at the bottom right](../../assets/workbench/en-tasks-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-tasks-4k.png)

**How do I return?** Check the device name and address on the floating control in the device window. Drag it aside if it covers a control. Select **Back to Workbench**, press `⌘[` on macOS or press `Alt+←` on Windows or Linux. Returning hides the device window. Double-click the same task during this session to resume editing. Save before closing the window, reconnecting, removing the device or signing out. See the [Web User Manual](../user-manual/index.md) for editor instructions.

!!! warning "Batch commands affect running tasks"
    Check the device filter, search results and the device and task counts in the confirmation dialog. To finish watching a stream, close its preview tile or floating window.

## 6. Organize tasks by area { #groups }

1. Switch to **All devices** and clear the search field. Drag Entrance onto Loading bay and release to create a group.
2. Open the group, select **Rename**, enter Priority areas and confirm. Drag additional tasks onto the group card to add them.
3. Each row represents one task. Check the status dots, member count and bell badges. Select the group bell to review alarms for its members. Drag a member onto empty workspace or use its menu to remove it from the group.

Groups are stored on this workstation. Selecting East Gate temporarily hides members from Warehouse. Text searches show individual tasks. Clear the search to restore the group view.

## 7. Watch live video { #live }

- **One channel**. Select the eye on a running task. Move or resize the floating window while browsing the task list.
- **Quick comparison**. Drag a task to the preview bar at the bottom of the page. Add more tasks and change the layout as needed. Closing one tile ends only that preview.
- **Fixed positions**. Open **Live views**, choose the four-tile layout and select channels on the right. To choose their positions, drag East Gate · Entrance and Warehouse · Loading bay into the two top tiles. Check the labels against the pictures.

[![Four empty preview tiles with channel names, source devices and running states on the right](../../assets/workbench/en-live-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-live-4k.png)

Workbench supports up to 16 simultaneous live views in total. Device connection limits, bandwidth and decoding capacity can reduce that number. For a reachable H.264 RTSP output, Workbench can convert the stream to WebRTC locally. Without RTSP, a compatible device can provide WebRTC over the LAN after authorizing access and matching the task ID.

## 8. Investigate an alarm { #alarms }

1. Open **Alarm history** to review the current scope. Select a task or group bell to narrow the list. On a new notification, **View** locates the event and **Ignore** dismisses the notification.
2. In **Unread**, select an event and check its source, task and time. Click the row to inspect the details and message. If a snapshot is present, hover to preview it or double-click it to enlarge.
3. In the example, the Perimeter task on East Gate reported an alarm at **10:34:34**. Note the date and time, then find the recording covering that moment in the next section.

[![Alarm drawer showing the Perimeter event, its source, timestamp and read status](../../assets/workbench/en-alarms-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-alarms-4k.png)

**Select all** selects the current page. **Mark all read** and the administrator's clear action apply to the current filter. Alarms that arrive during confirmation are retained. Clearing local entries leaves the device's original records intact. Workbench retrieves snapshots on demand, so archive any evidence you need promptly.

## 9. Play, download and delete recordings { #recordings }

1. Open **Recordings** and choose East Gate. On the left, open **All tasks → Perimeter → 2026-12-12**. Use search to narrow the list. Drag the divider to reveal the full time column.
2. Find the **0:09** clip starting at **10:34:32**. The alarm is about two seconds into this clip. Hover to preview it, double-click to play it or drag it to a particular tile.
3. Choose one, four or nine channels. Drag the preceding **10:34:20** clip into another tile to see what happened earlier. Changing the device scope closes players for hidden devices.
4. Right-click the recording and select **Download**. Choose a local destination, open the downloaded file and verify its time and contents.

[![Three Perimeter recordings and four playback tiles, with the alarm falling inside the first clip](../../assets/workbench/en-recordings-4k.png){ loading="lazy" width="3840" height="2160" }](../../assets/workbench/en-recordings-4k.png)

!!! danger "Deleting a recording removes the original file on the device"
    The delete command is visible only to Workbench administrators when the device grants `media.manage`. You can select multiple files on the current page. Check the device, date and filenames before confirming. Download and verify any clips you need to keep. Workbench cannot restore deleted files.

## 10. Reconnect, back up and hand over { #maintenance }

- **Address or certificate changed**. Use **Devices → Reconnect** for the original device. Check its new address and certificate. When the pinned fingerprint is unchanged, reuse access if offered. For a system-trusted certificate, reuse requires an unchanged address. Verify a replacement pinned certificate and authenticate again. Workbench retains history and sync progress when the device identity matches.
- **Remove a device**. Removing it clears its local index. Tasks and recordings remain on the device. Revoke the issued client on the device if it is no longer needed. For an address change, use Reconnect first.
- **Upgrade or hand over**. Record the version and online device count, save edits and exit Workbench. Back up the entire `AIBOX/Workbench` folder under the current operating system user's configuration directory, usually `%AppData%\AIBOX\Workbench` on Windows. Restrict access to the backup. When rolling back, restore the matching pre-upgrade database.

## 11. Troubleshooting { #help }

| Symptom | What to check |
| --- | --- |
| Discovery finds no devices | Expand **Discovery details**. If queries were sent but no replies arrived, check the network interface, LAN UDP replies and firewall settings, or enter a reachable address manually. |
| Sign-in keeps failing | Check whether the prompt is for Workbench or the device. After five failed local attempts, wait 30 seconds. Another administrator can reset a local password. |
| Tasks are visible while a device is offline | You may be seeing the last synchronized snapshot. Check **Last sync** and **Sync details**. Normal sync intervals are about 3 seconds for alarms, 10 seconds for tasks and 30 seconds for recordings. |
| A task has no live picture | Check that it is running and verify H.264 output or device WebRTC authorization. Close other previews if the connection limit has been reached. |
| An alarm has no snapshot | Check that the device signaling service supports snapshots and the client has `alarm.read`. The local index cannot restore images removed by the device. |
| A new clip is missing | Check the source, date and whether the device finished writing the file. Wait a few seconds and select **Refresh**. Playback requires an existing recording on the device. |
