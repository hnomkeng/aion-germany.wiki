Maybe i can help [credits to Falke_34]

1. First of all get these things:
• Java jdk is already in your Starterpack

• Aion Server Starterpack  = https://mega.nz/#!hTZ1USiR!d_JtJSR4Ic08o0ILYDVn4PfsdM5dfEdffFjapAI60x8

• Aion Emulator Files = https://github.com/AionGermany/aion-germany.git

1a. Compile The Serverfiles

Note = Extract the Game- and Loginserver into you Starterpack folders (folders are already there)
But care = Dont overwrite your StartXXX.bat files

2. Set your Systemvariables
Goto > System Control > System and safety > System > Advanced settings > environment varbiables > Systemvariables > New

Make 2 New Rules:
JAVA_HOME
Path = your java jdk from Starterpack : *\AionEmulator_4.9\Aion\Jdk\bin
(Make sure you have the "\bin" included)

Path
Path = your installed java, mostly : C:\Program Files (x86)\Java\jre1.8.0_111\bin
(Make sure you have the "\bin" included)

2.1 Ports and Network Configs Just if you want to put the Server Online!

Nice Guide by Falke = http://forum.ragezone.com/f588/aion-emu-online-1002808/
• Note = Port80 is mostly a Systemport, try to Google for it

3. Now we get to the Server thing itself
3.1 Databases
• Start your UniController (*\AionEmulator_4.9\UniServerZ\UniController.exe)
• Set the password "aion"
• Start MySQL (Apache is only for Website)
• Open Navicat Protable (*\AionEmulator_4.9\NavicatPortable\NavicatPortable.exe

• Click on Connection > MySQL
• Name = prefer Aionserver (Name it like whatever you want)
• Password = aion

Note = Read carefully!
• Double click on Aionserver then right click and "New Database..."
• Create one named "al_server_gs" and another named "al_server_ls"
• Double and right click on "al_server_gs" and Exequte SQL File... > Now search in AL-Game > sql : al_server_gs.sql
Click on it and press open then Start.
Note = to make your Server work you have to execute the Updates, just search for it in *\AL-Game\sql : gameserver_restart_tasks.sql ; bonus_buff.sql
• Execute your Updates, Now do the same things for "al_server_ls"
• Exequte your SQL files for Loginserver : *\AL-Login\sql : al_server_ls.sql ; return_account.sql

3.2 Setting up your StartXXX.bat files
Go to your Serverfiles = AL-Game ; and search for StartGS2048 if you want 2GB Ram or StartGS_8G if you want faster 8GB Ram server
Note = Dont use more then the half of your avaible Ram!
Rightclick on it and Edit

Now you look for "REM SET PATH="text..." "
In "text..." you will set your Java jdk path from you Aion Starterkit = *\AionEmulator_4.9\Aion\Jdk\bin
As already said, make sure "\bin" is included in your path
As in the next line said, remove the "REM" before SET PATH

Now go to AL-Login and look for StartLoginServer.bat ; do the same thing again

Finally go to AL-Game and start your gameserver
Then go to AL-Login and start your loginserver

-- Now your server is ready to play, if i forgot something please tell me.

3.3 Setting up your Client
Go to your Aion 4.9 Client > "Gameforgelive>Games>yourlang>AION>Download
Put your "aion_start_local" in there
*\AION>Download>bin32
Put your NoIP.dll ( d3d8thk.dll ) in there

4. Serverrates

4.1 Serverrates
Main Server rates @AL-Game\config\main\rates.propeties
very self explanatory, Retail rate for exp is = 0.125
Note = You have to keep the 1x rates at all EXP stuff for retail rates, if you put it down you will get less then normal
Note = You have to type "." instead of "," bc... i dont know just do it, i guess american system


Final note = sry for my bad english Big Grin
lg Nik! 