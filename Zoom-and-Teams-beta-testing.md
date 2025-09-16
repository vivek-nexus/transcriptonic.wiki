Zoom and Teams support is in beta! :tada:

> **If you find any bugs or have feedback, please [create an issue](https://github.com/vivek-nexus/transcriptonic/issues).**


<br />
<br />

# Enable Zoom and Teams in beta
1. Open the extension popup and enable Zoom/Teams transcripts.
2. Allow for permission to access Zoom and Teams, when prompted.
3. Join a meeting in the browser.


**For Zoom**

Zoom makes it extra hard to join a meeting in the browser and forces people to use the Zoom app :roll_eyes:. Here's how you can join a Zoom meeting in the browser:
1. Cancel when prompted to open the app. 
2. Click "Join" button again and cancel again :roll_eyes::roll_eyes:. Now you should see a button to join from your browser.

If your calendar is connected to Zoom, use the Zoom web app so that you can join meetings directly from there, instead of clicking on a meeting link everytime.

<br />
<br />



# Known issues
## Zoom
1. Captions have to be manually switched on in every meeting.
2. If the video of the person speaking is ON, the person name in the transcript is a randomised hash. If the same person speaks with video OFF at some point, then their name will be saved and remembered in the future. So TranscripTonic learns and gets better over time.
3. Person name is sometimes undefined.
4. Chat messages are not saved.
5. Transcript may be inaccurate in a small number of edge cases.

## Teams
1. Captions have to be manually switched on in every meeting.
2. Chat messages are not saved.
3. If meeting host selects the dropdown next to leave button and ends/leaves the call, transcript is not immediately downloaded. However, it will be auto recovered before start of next meeting or it can be manually recovered from the last 10 meetings page.
