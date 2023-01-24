# How to install TaverAI and connect to NovelAI Step-by-Step (on the example of windows 7/10)
### 1.Dowonload Node.js
For Win x64 [Download Node.js](https://nodejs.org/download/release/v19.1.0/node-v19.1.0-x64.msi) <br>
[For other systems](https://nodejs.org/download/release/v19.1.0/)
### 2. Run the file as an administrator

### 3. Press "Next" all time, all options are by default. Waiting for the installation to finish
<img src="img/1.png" /><br>
### 4. Download TavernAI and Unzip archive 
https://github.com/TavernAI/TavernAI/archive/refs/heads/main.zip
### 5. Go to root folder and run "Start.bat"
<img src="img/2.png" /><br>
### 6. Wait 1-20 sec, at the first launch, some modules will be installed
When we see this line it means that the TavernAI is running. Open http://127.0.01:8000<br>
<img src="img/3.png" /><br>

### 7. Get NovelAI api key
1. Login to NovelAI through the website.

2. Create a new story, or open an existing story.

3. Open the Network Tools on your web browser. (For Chrome or Firefox, you do this by pressing Ctrl+Shift+I, then switching to the Network tab.)

4. Generate something. You should see two requests to api.novelai.net/ai/generate-stream, which might look something like this:</p>
<img src="img/1_novel.png"><br>
5. Select the second request, then in the Headers tab of the inspection panel, scroll down to the very bottom. Look for a header called Authorization:<br>
<img src="img/2_novel.png"><br>
The long string (after "Bearer", not including it) is your API key.<br>
### 14. Go to TavernAI and open right menu
<img src="img/10.png" /><br>
### 15. Click "Settings"
<img src="img/11.png" /><br>
### 16. Select NovelAI API
<img src="img/3_novel.png" /><br>
### 17. Insert your api key here and click "Connect"
<img src="img/4_novel.png" /><br>
### If a green indicator appears, then the connection was successful! Now you can choose a character and write something to him!