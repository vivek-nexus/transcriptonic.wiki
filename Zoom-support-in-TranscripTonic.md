# Help me test Zoom support in TranscripTonic please?

# Installing unpacked extension
1. Download the unpacked extension zip file from GitHub using this [link](https://raw.githubusercontent.com/vivek-nexus/transcriptonic/refs/heads/zoom/extension-unpacked.zip)
2. Open `chrome://extensions` in a new Chrome tab
3. Enable "Developer mode" from top right corner
4. Drag and drop the unpacked extension zip file to complete the installation process
5. If drag and drop of zip file does not work, unzip the file. Click on "Load unpacked" in chrome extensions page and select the `extension-unpacked` folder to complete the installation process.
6. Join a Zoom meeting in the browser.

<br />
<br />

# Known issues
1. Captions have to be manually switched on in every meeting. Too complicated to solve in automated fashion at the moment.
2. If the video of the person is ON, the meeting name will be a random hash. If at least once the same person speaks with video off, their name will be saved and will be used next time even their video is ON.
