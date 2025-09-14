Zoom support is coming soon! :tada:  Get early access and share feedback.

> **If you find any bugs or have feedback, please [create an issue](https://github.com/vivek-nexus/transcriptonic/issues).**


<br />
<br />

# Testing process
1. Download the unpacked extension zip file from GitHub using this [link](https://raw.githubusercontent.com/vivek-nexus/transcriptonic/refs/heads/zoom/extension-unpacked.zip)
2. Open `chrome://extensions` in a new Chrome tab
3. Enable "Developer mode" from top right corner
4. Drag and drop the unpacked extension zip file to complete the installation process
5. If drag and drop of zip file does not work, unzip the file. Click on "Load unpacked" in chrome extensions page and select the `extension-unpacked` folder to complete the installation process.
6. Open the extension popup and enable Zoom transcripts. Allow for permission to access zoom.us sites, when prompted.
7. Join a Zoom meeting in the browser. Cancel when prompted to open the app. Click "Join" button again and cancel again (yeah great job there Zoom :roll_eyes:). Now you should see a button to join from your browser.


<br />
<br />



# Known issues
1. Captions have to be manually switched on in every meeting. Too complicated to solve in an automated fashion due to different variations of the Zoom UI.
2. If the video of the person is ON, the person name in the transcript is a randomised hash. If the same person speaks with video OFF at some point, then their name will be saved and will be used next time even their video is ON.
3. Chat messages are not saved.
4. Transcript may be inaccurate in a small number of edge cases.