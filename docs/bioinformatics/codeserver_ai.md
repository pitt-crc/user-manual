## Using VS Code Chat through Code Server

### Prerequisites
	•	An active Pitt CRC account with access to the HTC cluster
	•	Pitt VPN connection if you are off campus (check CRC documentation if the login page does not load)

### Step 1: Log in to Open OnDemand
	1	Open your browser and go to https://ondemand.htc.crc.pitt.edu.
	2	Sign in with your Pitt credentials (username and password, plus Duo/MFA if prompted).
	3	You will land on the Open OnDemand dashboard.
  
### Step 2: Launch Code Server
	1	In the top menu, click Interactive Apps.
	2	Select Code Server from the dropdown list.
	3	On the launch form, choose version 4.131.0 from the version dropdown.
	4	Fill in the resource request:
	◦	Number of hours: how long you need the session
	◦	Cores / memory: enough for your workload
	5	Click Launch.
	6	Wait for the session card to change from Queued to Running (this can take a minute or more depending on cluster load).
	7	Click Connect to Code Server. VS Code opens in a new browser tab.

![](../_assets/img/bioinformatics/code_server_ai_1.png)

### Step 3: Install the Local Model Provider Extension
	1	In the Code Server window, open the Extensions view:
		Click the Extensions icon in the left sidebar, or
		Press Ctrl+Shift+X (Windows/Linux) or Cmd+Shift+X (Mac)
	2	In the search box, type Local Model Provider.
	3	Find the extension in the results and click Install.
	4	When installation finishes, reload the window if prompted (Reload Window).

![](../_assets/img/bioinformatics/code_server_ai_2.png)

### Step 4: Connect to the Local LLM
#### Add a Custom Endpoint
	1	Open the Command Palette (Ctrl+Shift+P on Windows/Linux, Cmd+Shift+P on Mac).
	2	Search for Manage Language Models and select it.
	3	Click + Add Models, then choose Custom Endpoint.
	4	Enter a Group Name of your choice (e.g., CRC Local LLM).

![](../_assets/img/bioinformatics/code_server_ai_3.png)

![](../_assets/img/bioinformatics/code_server_ai_4.png)

![](../_assets/img/bioinformatics/code_server_ai_5.png)

![](../_assets/img/bioinformatics/code_server_ai_6.png)

#### Enter the API Key
	1	Open the key file on the cluster at: /vast/bioinformatics/vllm/muse_glimmer_api_key.txt
	2	Copy the key and paste it into the API key prompt.
Security note: Treat this key like a password. Do not share it or paste it into public places.

![](../_assets/img/bioinformatics/code_server_ai_7.png)

#### Select the API Type
	1	When prompted for the API type, select Chat Completions (the Chat Completions API).
	
![](../_assets/img/bioinformatics/code_server_ai_8.png)

#### Edit the Configuration File
	1	A JSON configuration file will open automatically.
	2	Find the url field and change it to the endpoint address shown in the figure.
	3	Save the file (Ctrl+S / Cmd+S).
A line listing the local LLM will appear under name. This is the model that will be available in Chat.

![](../_assets/img/bioinformatics/code_server_ai_9.png)

![](../_assets/img/bioinformatics/code_server_ai_10.png)

#### Start Chatting
	1	Open the Chat view.
	3	Type a prompt and press Enter. You can now chat with the local model.

![](../_assets/img/bioinformatics/code_server_ai_11.png)
