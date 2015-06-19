###Troubleshooting QZ Tray

1. **Error:**

 **"Could not find the main class: qz.ws.PrintWebSocketServer.  Program will exit."**

 _--OR--_

 **"Exception in thread "main" java.lang.UnsupportedClassVersionError: org/eclipse/jetty/server/Handler : Unsupported major.minor version 51.0"**

  ![image](https://cloud.githubusercontent.com/assets/12505463/7976168/9a6aac68-0a45-11e5-9f0b-96c8e3ac61af.png)

 **Cause:** Java 7 or higher is missing from the system.  Java 7 or higher is _required_ to run QZ Tray

 **Resolution:** Install Java 7 or higher from the [Oracle website](https://java.com/en/download/).

1. **Error:** 

  **The page was loaded over HTTPS, but ran insecure content from 'ws://localhost:8181': this content should also be loaded over HTTPS (wss://).**

  _--OR--_

 **Failed to construct 'WebSocket': An insecure WebSocket connection may not be initiated from a page loaded over HTTPS.**

 **Cause:** Some browsers block or warn about the non-secure access of resources when loading a page over HTTPS.

 **Resolution:** HTTPS is supported on versions 1.8.92 and higher so as long as it is install via the full Desktop installer, which configures the system for proper wss:// (compatible with HTTPS).