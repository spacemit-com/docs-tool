---
sidebar_position: 3
---

# Remote Access

## Overview

**Remote Access** is used to work with devices across computers. The entry is in the **Remote Access** section at the bottom of the **Development Tools** page and includes two features:

- **Remote Device Sharing**: Sign in to the same account on two computers. With the P2Proxy service running on one computer, you can access its Studio and connected devices from the other computer.
- **Remote Assistance**: Generate an access code for a device to share it temporarily with others, or use a code to connect to someone else's device.

## Remote Device Sharing

Remote Device Sharing uses the P2Proxy proxy service. Log in to the same account on both computers, then start the proxy on Computer A. Computer B can then access SpacemiT Studio and the devices connected to Computer A, with no port forwarding or public IP required. The proxy connection is end-to-end encrypted.

### Usage Steps

#### Step 1: Start the Proxy on Computer A (Host)

1. Open the **Development Tools** page and find the **Remote Access** section
   ![Remote Access section of the Development Tools page](../../static/remote_gateway.png)

2. Click the **Remote Device Sharing** card to open the settings dialog
   ![Remote Device Sharing configuration dialog](../../static/remote_gateway_00.png)

3. Click **Start Proxy**

4. Wait for the status to change to **Running**
   ![Proxy running status](../../static/remote_gateway_01.png)

   The **Remote Device Sharing** card status will also update to **Running**
   ![Card shows running status](../../static/remote_gateway_02.png)

   > Computer A is now ready to accept remote connections.

#### Step 2: Connect from Computer B (Remote)

1. Open SpacemiT Studio on Computer B
2. Log in using the **same account** as Computer A
3. Click the **Settings** icon (lower-left corner)
4. Find **Enable remote gateway** and turn it on
   ![Remote Gateway settings toggle](../../static/setting_01.png)

5. You're connected! You can now access Studio and devices on Computer A

### Troubleshooting

**Connection fails?**

- Make sure both computers are logged into the same account
- Check that the proxy status on Computer A shows "Running"
- Verify both computers have internet access

**Slow connection?**

- Check your network speed and latency

## Remote Assistance

**Remote Assistance** lets you temporarily share a device with someone else, or use an access code to connect to their device. Unlike [Remote Device Sharing](#remote-device-sharing), it shares individual devices. Once connected, the device appears in your device list.

The page has two tabs: **Shared by me** and **Joined devices**.

### Share a Device

#### 1. Open the Remote Assistance Page

Go to the **Development Tools** page and click **Remote assistance** in the **Remote Access** section.

![Remote assistance entry on the Development Tools page](../../static/remote_assist_entry.png)

When the device is online, you can also click the **Share device** icon in the upper-right corner of its device card under **Devices** on the home page. This opens the sharing dialog directly.

![Share device icon on the Current Device card](../../static/remote_assist_device_share_btn.png)

After sharing starts, the card shows a **Shared** label.

![Current Device card marked as shared](../../static/remote_assist_device_card.png)

#### 2. Start Sharing

On the Remote Assistance page, click **New share** in the upper-right corner. If you open the sharing dialog from a device card, it appears directly.

![Remote Assistance page with the New share button](../../static/remote_assist_overview.png)

#### 3. Configure Sharing Settings

- **Company**: Required. The person connecting will see this name to identify the device's organization.
- **Valid for**: Select 30 minutes, 2 hours, or 1 day.
- **Screen recording**: Enabled by default. Allows the other person to record the device screen.
- **Serial Port**: Enabled by default. Select which serial ports they can access.

![Share device settings dialog](../../static/remote_assist_share_dialog.png)

#### 4. Generate and Send the Authorization Code

Click **Generate code**, then send the code to the other person. Click **Copy all** to copy the code and company name.

![Generated access code and share controls](../../static/remote_assist_share_code.png)

The dialog also provides these actions:

- **Extend**: Extend the code's validity period.
- **Screen recording** and **Serial Port**: Enable or disable the corresponding permissions.
- **Log**: View the operation log.
- **Open in manage page**: View this share on the Remote Assistance page.
- **Stop sharing**: End the sharing session immediately.

#### 5. Manage Shared Devices

Sharing records appear under the **Shared by me** tab. A new share starts with the **Waiting** status.

- View the device, access code, creation and expiration times, the number of connected users (up to 2), and who connected.
- Adjust the **Recording** and **Serial** permissions.
- Click **Extend** to extend the code's validity period or **Stop** to end the share.
- Click **Log** to view the operation log.

![Share records and available controls](../../static/remote_assist_share_record.png)

### Connect to a Shared Device

#### 1. Open the Connection Wizard

There are two ways to open the **Connect Your Device** wizard:

- On the Remote Assistance page, click **Join device** in the upper-right corner:

  ![Join device button on the Remote Assistance page](../../static/remote_assist_join_page_entry.png)

- Alternatively, click **New device** at the top of the Studio home page:

  ![New device button on the Studio home page](../../static/remote_assist_join_home.png)

#### 2. Select Remote Assistance

In the **ADD VIA** drop-down list at the bottom-left of the wizard, select **Remote assistance**. Other available connection methods include ADB, SSH, and Cloud.

![Remote assistance option in the Add method list](../../static/remote_assist_join_method.png)

#### 3. Enter the Authorization Code

Enter the **12-character access code** provided by the device owner.

![Access code entry](../../static/remote_assist_join_code.png)

The app looks up the code and displays the **Company**, **Device**, and **Valid until** fields. Verify the device information, then click **Connect**.

![Device details and Connect button](../../static/remote_assist_join_preview.png)

#### 4. Use the Connected Device

After a successful connection, the device appears in the home page device list, labeled **Remote assistance · ADB** and showing its sharing source.

![Connected remote-assistance device](../../static/remote_assist_join_connected.png)

You can use it like a local device: the card provides **Terminal**, **Files**, **Serial**, **Desktop**, **IDE**, and **Enter Flashing** buttons.

#### 5. View Connection Records or Disconnect

Under the **Joined devices** tab on the Remote Assistance page, you can view the company name, access code, device serial number, sharing party, connection time, and expiration time.

- **Log**: View operation records for the device.
- **Disconnect**: End the current connection.

![Joined device record and controls](../../static/remote_assist_join_list.png)

Once a share expires, its access code can no longer be used to connect. Contact the device owner to create a new share.

### Remote Desktop

After connecting to a device, click **Desktop** on its device card to access and control its desktop remotely:

![Remote desktop](../../static/remote_assist_desktop.png)

The top toolbar provides these options:

- **Record**: Click to start recording. While recording, you can pause or finish and save it.

  ![Recording in progress](../../static/remote_assist_desktop_recording.png)

- **Recording quality**: Click the drop-down arrow next to the **Record** button to switch between **Standard** and **High**.

  ![Recording quality options](../../static/remote_assist_desktop_quality.png)

- **Recordings**: View recordings saved on the local machine.
- **Screenshot**: Save the current remote desktop view as an image on the local machine.
- **Fullscreen**: Display the remote desktop in fullscreen mode.
- **Disconnect**: End the remote desktop connection.

Click **Recordings** to view saved recordings, used storage space, and the storage path. You can copy the path, play recordings, or delete them. Recordings are saved locally in the `download/recordings/` directory on the machine running the application; they are not uploaded to the cloud. The app currently displays a storage limit of 10 GB.

![Local recordings and storage information](../../static/remote_assist_desktop_files.png)

You can also click **My recordings** in the upper-right corner of the Remote Assistance page to open the same recording list.

![My recordings button on the Remote Assistance page](../../static/remote_assist_myrecordings.png)
