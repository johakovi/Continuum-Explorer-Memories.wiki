
# Custome Theme Pack

After Memories M6 release you can make your own theme or use other user created themepack!

Examples and instruction [here](https://github.com/johakovi/Continuum-Explorer-Memories/tree/master/Pack)

***

# Adding storage

Adding storage to File Manager or Game Manager.
To add storage follow from the screenshots below this text:



 **For File Manager:**

<img width="966" height="543" alt="Screenshot_20260604_133711_Continuum Explorer" src="https://github.com/user-attachments/assets/a30650c4-d59d-4337-829d-b728eb7548e4" />



 **For Game Manager:**

<img width="966" height="543" alt="Screenshot_20260604_133732_Continuum Explorer" src="https://github.com/user-attachments/assets/3949b218-cf8d-49b2-bdb1-552e9f718d91" />

After pressing the button opens Android own File Manager aka SAF.
From there you can choose directory that isnät otherwise available, like for the game storage or cloud service.
You can find those in righ bar.

<img width="966" height="543" alt="Screenshot_20260604_133801_Files" src="https://github.com/user-attachments/assets/997374e1-0422-4d7d-b475-e9f390ac517e" />

<img width="966" height="543" alt="Screenshot_20260604_133826_Files" src="https://github.com/user-attachments/assets/b31f457e-2762-47ac-b2a0-ecb2535faee4" />

***


# Adding directory or cloud service and starting FTP server

Press "three dot button" shown like in the picture:


<img width="683" height="587" alt="kuva" src="https://github.com/user-attachments/assets/e196a013-8fa4-48d2-98d0-82de82b0014e" />





It opens menu, where you can add storage or start FTP server:

<img width="683" height="587" alt="Screenshot_20260529_215704_Continuum Explorer" src="https://github.com/user-attachments/assets/8d6b8092-bf2d-480b-99e0-3728714e37c9" />





FTP server uses in default username "admin" and password "admin". Those can be changed in settings menu under "FTP Server Credentials"


You can add FTP, SFTP, WebDav and SMB network storages, but for using cloud service, like Google Drive you need to add "Add storage" button.
It then opens SAF view, where you navigate to your Google Drive or any other cloud service provider.

***

# Game Saves Manager

You can use Game Saves Manager, well... Manage your save files for supported games!
Right now it's beta feature and list isn't complited at all...

**Supported games:**
- Art of Rally
- Bomb Squad
- Dadish3D
- Easy Delivery Co.
- Endling
- Everlasting Summer
- Grand Theft Auto: San Andreas
- KOTOR
- KOTOR II
- Monument Valley 3 (EGS)
- Neverless to Everless (Selfies)
- Pocket City 2
- SENTINEL519
- Snufkin: Melody of Moominvalley
- Stardew Valley
- Subnautica
- Subnautica Below Zero
- The Sun Origin
- The Were Cleaner
- Vector
- Wreckfest
- Wytchwood
- Zalith Launcher 2

**Emulators:**
- PSP (PPSSPP) (`primary:PPSSPP` and `primary:Documents/Emulator` directories supported.)
- PS1 (DuckStation)
- PS2 (NetherSX2)
- Dolphin Emulator
- PSVita (Vita3K)
- Nintendo DS (MelonDS) (`primary:Documents/Emulator/DS` and `primary:MelonDS` directories supported.)
- Winlator Cmod (You need to add it from the "`+ Add Storage`" button from "three dot menu" or from "Game Manager" and add storage from SAF menu)

**Unsupported games:**
- Jet Car Stunt 2
- Dead Cells
- Limbo
- Machinarium
- Morphite
- Northgard
- Rush Rally 3
- Crazy Taxi Classic
- Plants vs Zombies FREE
- Heroes and Castles 2
- Shell Racing
- Hill Climb Racing
- Winlator

**Planned support:**
- Nothing yet




Full list: [GameSavesManager.kt](https://github.com/johakovi/Continuum-Explorer-Memories/blob/master/app/src/main/java/com/troikoss/continuum_explorer/managers/GameSavesManager.kt)

For sending save files or just manipulating them you can use Game Saves Manager FTP Server (whew... long name for that)
Just long touch or right-click on "Game Saves" icon in library and start FTP server:

<img width="683" height="587" alt="kuva" src="https://github.com/user-attachments/assets/ea893343-c4c5-47e4-af18-12756beae46a" />
