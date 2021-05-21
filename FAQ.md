
## Trouble shooting

### Only 1st screen is shown. Can I show 2nd screen?
If you are using UltraVNC, open the settings of UltraVNC Server, go to a tab `Screen Capture`, and please ensure `Show Secondary Display` is checked.
Then, on OBS Studio, right click the VNC source item, open `Transform` -> `Edit Transform`, and set `Crop` options to hide the 1st screen.

### Nothing is shown
- Please check another VNC client can connect your VNC server.
  - If failed, ensure your VNC server is running, you have correct IP address and port number, and firewall is configured to pass the VNC connection.
  - If succeeded, please ensure the host, port settings are same.
- Check the log file of OBS Studio.
- If your server is MacOS, please ensure `Color level` is set to `24-bit`. Unfortunately, `8-bit` and `16-bit` don't work for MacOS.

## Performance and quality

### How the latency is?
It depends on your CPU and network speed.
This plugin itself displays the frame as soon as it receives.

Since the VNC is designed for remote desktop purpose, usually the latency is not noticeable.

### Image is jaggy
Please try to disable `Enable JPEG`
