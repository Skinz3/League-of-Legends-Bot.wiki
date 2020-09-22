 ### Ensure your display settings are configured correctly
   ![alt text](https://i.imgur.com/h3BZVJX.png)  
   ### Then go to league of legends client and set windows size to `1600 * 900`
   ![alt text](https://puu.sh/FyhQs/e8a84b1ad9.png) </br>
   ### Now go to this screen: 
   ![alt text](https://puu.sh/FyhP1/9c3a9c8aac.png) </br>
   ### Start `\Binaries\LeagueBot.exe` as Administrator.
   ### Type `StartCoop`

   ### Take a cup of tea 🧁
   
   ### Common issues

> Bot warning: `Unable to set league of legends settings. (Probably due to permission restrictions.)`

* Try to run LeagueBot as administrator.
* If that doesn't solve the problem set your league settings manually:
* In `Options->Video` Set **Resolution** to `1024*768` and **Windowed mode* to `Windowed`
* In Game : `Options->Interface` click `Restore Defaults`

> The bot is stuck at `Waiting for the game to load` or `Finding Match` what can i do ?

* Ensure that you have completed all of the client configuration steps [here](https://github.com/Skinz3/League-Of-Legends-BOT/blob/master/Readme.md#installation). 
* Remember your client has to be in **English**
* Start a game, `Options->Interface` and click `restore defaults`
* `Options->Video` and `Restore defaults`

* Other tips : The bot is not compatible with **Windows 7** yet. And your client needs to be in **English**
* If the bot is still stuck please `#developper` on discord ! 

> How can i choose my champion when i start a coop game ?

* Go to `Binaries/Patterns/startCoop.lua` and modify variable `SELECTED_CHAMPION`

> Bot cannot start, there is a exception when loading Tesseract library

* Download vc_redist x86

> Still needs help ? Join our discord !