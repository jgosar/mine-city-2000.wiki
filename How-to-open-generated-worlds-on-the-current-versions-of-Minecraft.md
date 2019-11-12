Unfortunately, since this project was started quite some time ago (2014), it only generates Minecraft Java Edition worlds.
I currently don't have the time to change the inner workings of the project in order to support Minecraft for Windows 10.
However it is possible to transform the generated world into a Minecraft for Windows 10 world using the method described here:
[Convert Java Minecraft worlds to Bedrock with MCCTool Chest Tutorial](https://www.youtube.com/watch?v=LcqD1FPcF5o)

The steps that I followed were:
* Download the converter from here: [Download - MCC Toolchest](http://mcctoolchest.com/Download)
* Create two disposable worlds in Minecraft for Windows 10: test1 and test2
* Open the world test1 in MCC ToolChest
* In the app menu go to Tools>Convert>To Bedrock
* Paste the generated world's folder in the field Minecraft Java world folder
* Select the field Convert Into>Occupied Dimension
* Click Convert and wait for it to finish
* In the app menu click File>Save
* Close MCC ToolChest
* If you are lucky, you can now just open the world test1 in the game and you should see the city. But when i tried it the files were corrupted. If that is the case for you continue with the steps below.
* In file explorer go to C:\Users\[username]\AppData\Local\Packages\Microsoft.MinecraftUWP_8wekyb3d8bbwe\LocalState\games\com.mojang\minecraftWorlds
* Figure out which folders contain the worlds test1 and test2. (Look at the dates when they were created, and also test1 now has lots of stuff in the DB folder)
* Delete the db folder of test2 and paste into it the db folder from test1
* Open test2 in the game and you should see the city