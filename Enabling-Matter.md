## Matter Support in Homebridge

### What is Matter?

Matter is a new smart home connectivity standard that allows devices from different manufacturers to work together seamlessly. It's supported by Apple, Google, Amazon, and many other companies in the smart home industry. Matter provides a unified, secure way to connect and control smart home devices across different platforms.

With Matter support in Homebridge, you can now expose your Homebridge accessories not only to Apple HomeKit but also to other Matter-compatible platforms like Google Home, Amazon Alexa, and Samsung SmartThings - all from a single Homebridge setup.

### Important Notes

#### Experimental Feature
Matter support in Homebridge is currently **experimental / beta** and requires **Homebridge 2.0.0 or later**. Although Homebridge v2.0.0 itself is generally available, the Matter implementation within it is still being stabilised — the feature may not work perfectly with all accessories or setups, and breaking changes may occur in future updates.

#### Plugin Developer Support Required
For a plugin to expose Matter accessories, the plugin developer must specifically add Matter support to their plugin. Simply enabling Matter in the Homebridge UI will not automatically make existing accessories available via Matter. You should only enable Matter for plugins that explicitly advertise Matter support.

#### Matter Accessories vs HomeKit Accessories
Matter accessories behave differently from traditional HomeKit accessories:
- Matter accessories appear on the Homebridge UI **Accessories** page alongside HomeKit ones, where you can view and control them
- Rooms, scenes and automations are managed in the Home app or other Matter-compatible controllers
- Each Matter bridge needs to be paired separately with your smart home platform

### Enabling Matter Support

#### 1. Matter on the Main Homebridge Bridge

If the plugin that exposes Matter accessories is running on your main Homebridge bridge, then you need to enable Matter via the settings. This enables Matter accessories to be published on the main Homebridge instance.

**How to Enable:**

1. Navigate to **Settings** in the Homebridge UI
2. Scroll down to the **Matter Settings** section
3. Toggle **Enabled** to turn on Matter support
4. Configure the **Port** (must be between 1025 and 65533, and unique from other ports)
   - The UI will validate that the port is available and not reserved
   - Reserved ports that cannot be used: 5353, 8080, 8443
5. Click the save icon to apply changes
6. Homebridge will automatically restart to apply the Matter configuration

<img alt="Enable Matter on Main Bridge" src="https://github.com/user-attachments/assets/278084f0-cedb-4a26-8af4-7bca50c8ee13" />

**When to Use This:**
- When you want plugins running on the main bridge to expose Matter accessories
- When you're not using child bridges

**Important:** If you're only using Matter with child bridges, you do not need to enable Matter on the main bridge. Child bridges have independent Matter settings.

#### 2. Matter on Child Bridges

If the plugin that exposes Matter accessories is running inside a child bridge, then you must enable Matter specifically for this child bridge.

**How to Enable:**

1. Navigate to **Plugins** in the Homebridge UI
2. Find the plugin you want to configure
3. Click **Settings** for the plugin
4. Expand the **Child Bridge Settings** section
5. Check **Enable Matter** (this option only appears if your Homebridge version supports Matter)
6. Configure the Matter port for this child bridge (1025-65533)
7. Save the configuration
8. Restart the child bridge for changes to take effect

<img alt="Enable Matter on Child Bridge" src="https://github.com/user-attachments/assets/c794b3ee-4589-460c-9202-685ea8e8b7c7" />

**When to Use This:**
- When you're running plugins as child bridges
- When you want different plugins to have separate Matter bridges
- For better isolation and reliability of Matter accessories per plugin

**Port Configuration:**
Each child bridge's Matter port must be unique. The system will validate that the port is not already in use by another bridge or service.

### Pairing Matter Bridges with Smart Home Platforms

#### Viewing the Pairing Code

After enabling Matter, you need to pair your Matter bridge with your smart home platform (Apple Home, Google Home, etc.).

**For the Main Bridge:**

1. Navigate to the **Status** page in Homebridge UI
2. Add the **Matter Pairing Code** widget if it's not already visible:
   - Click the widget management button
   - Select "Matter Pairing Code" from the available widgets
3. The widget displays:
   - A QR code for easy pairing
   - An 11-digit pairing PIN code
   - The pairing status (Paired/Not Paired indicated by a green or gray icon)

**For Child Bridges:**

1. Navigate to **Plugins** in the Homebridge UI
2. Find the plugin with a child bridge
3. Click on **Bridge Settings** for that plugin
4. After enabling Matter, return to this screen after Homebridge restarts
5. The pairing QR code and PIN will be displayed

#### Pairing Process

The exact pairing process varies by platform, but generally:

1. **Apple Home:**
   - Open the Home app on your iPhone or iPad
   - Tap the "+" button to add an accessory
   - Scan the QR code from the Matter Pairing Code widget, or
   - Enter the 11-digit PIN code manually
   - Follow the on-screen instructions

2. **Google Home:**
   - Open the Google Home app
   - Tap "+" → "Set up device" → "Works with Google"
   - Look for the Matter device and scan the QR code or enter the PIN

3. **Amazon Alexa:**
   - Open the Alexa app
   - Tap "Devices" → "+" → "Add Device"
   - Select "Matter" and follow the setup process

#### Pairing Status

The Matter Pairing Code widget shows the current commissioning status:
- **Green link icon + "Paired"**: The Matter bridge is successfully paired with a controller
- **Grey link icon + "Not Paired"**: The bridge is ready to be paired but hasn't been connected yet

### Managing Matter Configuration

#### Changing the Matter Port

If you need to change the Matter port (for example, due to a port conflict):

**For Main Bridge:**
1. Go to **Settings** → **Matter Settings**
2. Update the **Port** field to a new valid port number
3. Save the changes
4. Homebridge will restart automatically

**For Child Bridges:**
1. Go to **Plugins** → Select the plugin → **Settings**
2. Update the Matter port in the child bridge configuration
3. Save and restart the child bridge

**Note:** Changing the port will require you to re-pair the Matter bridge with your smart home platforms.

#### Disabling Matter

**For Main Bridge:**
1. Go to **Settings** → **Matter Settings**
2. Toggle **Enabled** to off
3. Confirm in the dialog
4. Homebridge stops publishing the Matter bridge and restarts. The Matter pairing data is kept, so you can turn Matter back on later without pairing again

**For Child Bridges:**
1. Go to **Plugins** → Select the plugin → **Settings**
2. Uncheck **Enable Matter** in the child bridge settings
3. Save and restart the child bridge

**Important:** When disabling Matter:
- Matter controllers (like Apple Home) will show the accessories as "No Response" until you turn Matter back on
- If you do not plan to turn it back on, remove the bridge from your Matter-compatible apps

#### Removing Individual Matter Accessories

Matter accessories can be removed through the Homebridge UI:

1. Navigate to **Settings** → **Accessories** section
2. Use the **Remove Individual Accessories** or **Remove Bridge Accessories** options
3. Select the Matter accessories or bridges you want to remove
4. Confirm the removal

Alternatively, you can remove Matter accessories directly from your Matter controller (e.g., the Home app).

### Troubleshooting

#### Matter Bridge Not Appearing in Controller

If your Matter bridge isn't showing up when you try to add it:

1. **Check Matter is enabled:** Verify that Matter is enabled in Settings (for main bridge) or in the plugin's child bridge settings
2. **Verify port availability:** Ensure the configured port is not being used by another service
3. **Check network connectivity:** Make sure your Homebridge server and the device running your Matter controller are on the same network
4. **Review logs:** Check the Homebridge logs for any Matter-related error messages
5. **Restart Homebridge:** Sometimes a restart can resolve connectivity issues

#### Matter Storage Can Not Be Read

From Homebridge v2.5.1:

- **Stored Matter data that is damaged:** if matter.js can not read a bridge's stored data back (for example, a key it can not decode), Homebridge does not delete it. It renames the folder, adding `.corrupt-<time>` to its name, inside `storage/matter/{DEVICEID}/`. The log says where the data went. Restart Homebridge: the bridge then starts as a new, unpaired Matter bridge. Remove the old bridge from your controllers and pair it again.
- **Storage that can not be reached:** a system error, such as permission denied or a full disk, is not treated as damaged data. Nothing is renamed. Fix the cause, and the bridge comes back with its pairings.
- **Pairing code file that can not be read:** if `credentials.json` in `storage/matter/{DEVICEID}/` is there but can not be read (for example, because of its permissions), that Matter bridge fails to start, and the log says `The Matter commissioning credentials could not be read`. Homebridge does not make a new pairing code, so the code you saved stays correct. Fix the file's permissions, then restart Homebridge.

#### Accessories Not Showing Up

If you've paired the Matter bridge but don't see any accessories:

1. **Plugin support:** Verify that the plugin explicitly supports Matter accessories
2. **Check plugin documentation:** Read the plugin's documentation to understand how to enable Matter support
3. **Enable Matter in plugin config:** Some plugins may require additional configuration to enable Matter
4. **Review logs:** Look for any error messages from the plugin about Matter accessory registration
5. **Contact plugin developer:** If the plugin claims to support Matter but accessories don't appear, report the issue to the plugin developer

#### "No Response" Status

If your Matter accessories show "No Response":

1. **Check Homebridge status:** Verify that Homebridge is running
2. **Network issues:** Ensure your network is functioning correctly
3. **Child bridge status:** If using child bridges, verify the child bridge is running (check Status page)
4. **Matter bridge status:** Check if the Matter bridge shows as "Paired" in the Matter Pairing Code widget
5. **Restart the child bridge:** Try restarting the specific child bridge having issues

#### Port Conflicts

If you see errors about port conflicts:

1. **Choose a different port:** Try using a different port number in the Matter settings
2. **Check port range:** Ensure you're using a port between 1025 and 65533
3. **Avoid reserved ports:** Don't use 5353, 8080, or 8443
4. **Use automatic allocation:** For child bridges, the system can suggest available ports

#### After Updating Homebridge

If Matter stops working after a Homebridge update:

1. **Check version compatibility:** Verify that Matter is still supported in your Homebridge version
2. **Review release notes:** Check if there were any breaking changes to Matter support
3. **Re-pair if necessary:** You may need to unpair and re-pair your Matter bridge
4. **Update plugins:** Ensure your plugins are updated to versions compatible with the new Homebridge version

### Understanding the Differences: Main Bridge vs. Child Bridge

#### Main Bridge Matter Setup

**Advantages:**
- Single Matter bridge for all compatible plugins
- Simpler setup with one pairing process
- All Matter accessories under one bridge in your Matter controller

**Disadvantages:**
- All plugins share the same Matter instance
- If one plugin has issues, it may affect other plugins' Matter accessories
- Less isolation between plugins

**Best for:**
- Users with a small number of Matter-compatible plugins
- Simple setups where isolation isn't a concern
- When you want all accessories under a single Matter bridge

#### Child Bridge Matter Setup

**Advantages:**
- Complete isolation between plugins
- Each plugin has its own Matter bridge and port
- Issues with one plugin won't affect others
- Better for reliability and debugging
- Can enable Matter for only specific plugins

**Disadvantages:**
- Each child bridge needs to be paired separately
- More configuration required
- Multiple Matter bridges to manage

**Best for:**
- Users running multiple Matter-compatible plugins
- When you need maximum reliability and isolation
- Larger setups with many plugins
- When troubleshooting plugin-specific Matter issues

### Technical Details

#### Port Allocation

When you enable Matter, the system needs to allocate a port for the Matter bridge to listen on:

- **Main Bridge:** You manually specify a port (1025-65533, excluding reserved ports)
- **Child Bridge:** Each child bridge gets its own unique port (1025-65533)
- **Automatic Allocation:** The system can suggest an available port from the Matter port range set in **Settings** (default 5530-5541)

#### Storage

Matter bridge data is stored in the Homebridge storage directory:
- **Main Bridge Matter Storage:** `storage/matter/{DEVICEID}/`
- **Accessories:** `storage/matter/{DEVICEID}/accessories.json`

When Matter is turned off, this storage is kept, so the bridge keeps its pairing if you turn Matter back on.

#### Feature Flag

Matter support is controlled by a feature flag (`matterSupport`) that is only enabled for Homebridge **2.0.0** and later.

This ensures that Matter features only appear in the UI when using a compatible Homebridge version.

#### WebSocket Updates

The Matter Pairing Code widget uses WebSocket connections to provide real-time updates:
- Pairing status changes are reflected immediately
- Commission status updates automatically
- No need to refresh the page to see changes

### Best Practices

#### 1. Start Small
If you're new to Matter support in Homebridge, start by enabling it on a single child bridge with one plugin before expanding to multiple plugins or the main bridge.

#### 2. Document Your Setup
Keep track of which plugins have Matter enabled and which ports they're using. This makes troubleshooting easier.

#### 3. Regular Backups
Before making major changes to your Matter configuration, create a backup of your Homebridge setup using the built-in backup feature.

#### 4. Monitor Logs
When first setting up Matter, keep an eye on the Homebridge logs for any errors or warnings related to Matter.

#### 5. Plugin Updates
Keep your Matter-enabled plugins updated, as developers may release improvements to Matter support over time.

#### 6. Network Stability
Matter relies on network connectivity. Ensure your Homebridge server has a stable network connection with good signal strength.

#### 7. Use Child Bridges for Critical Accessories
If you have critical accessories that need maximum reliability, consider putting them on a child bridge with Matter rather than the main bridge.

### Frequently Asked Questions

#### Can I use both HomeKit and Matter at the same time?
Yes! Homebridge continues to support HomeKit while also supporting Matter. Your accessories can be available via both protocols simultaneously.

#### Will all my existing accessories become Matter accessories?
No. Only plugins that have been specifically updated by their developers to support Matter will expose Matter accessories.

#### Do Matter accessories show in the Homebridge UI?
Yes. Matter accessories appear on the **Accessories** page alongside HomeKit ones, where you can view and control them. Rooms, scenes and automations are still managed in your Matter-compatible controller (like Apple Home or Google Home).

#### Do I need to disable HomeKit to use Matter?
No, you can use both simultaneously. Matter is an additional feature, not a replacement for HomeKit.

#### Can I move accessories between the main bridge and child bridges?
Moving accessories between bridges requires reconfiguration. You would need to disable Matter on one bridge and enable it on another, which would require re-pairing.

#### What happens to my HomeKit accessories when I enable Matter?
Nothing changes with your HomeKit accessories. Matter operates alongside HomeKit without affecting existing HomeKit functionality.

#### Can I use Matter without the main Homebridge bridge?
Yes, you can use Matter only with child bridges by enabling Matter on specific child bridges without enabling it on the main bridge.

#### How many Matter bridges can I have?
You can have one Matter bridge on the main Homebridge bridge and one Matter bridge per child bridge. The practical limit depends on your available ports and system resources.

### Getting Help

If you're experiencing issues with Matter support that aren't covered in this guide:

1. **Check Plugin Documentation:** Many Matter-related issues are plugin-specific, so consult your plugin's documentation
2. **Review Homebridge Logs:** Look for error messages related to Matter in your Homebridge logs
3. **Homebridge GitHub:** Report issues with Matter support in Homebridge at [homebridge/homebridge](https://github.com/homebridge/homebridge)
4. **Plugin GitHub:** Report plugin-specific Matter issues to the plugin's repository
5. **Homebridge Discord:** Join the Homebridge Discord community for help from other users
6. **Homebridge Reddit:** Visit r/homebridge for community support and discussions

### Additional Resources

- [Matter Official Website](https://buildwithmatter.com/)
- [Homebridge Documentation](https://github.com/homebridge/homebridge/wiki)
- [Homebridge Plugin Development](https://developers.homebridge.io/)
- [Verified Plugins](https://github.com/homebridge/homebridge/wiki/Verified-Plugins)
