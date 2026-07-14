# Adding storage

Adding storage to File Manager or Game Manager.
To add storage follow from the screenshots below this text:



 **For File Manager:**

<img width="600" height="543" alt="Screenshot_20260613_003426_Continuum Explorer" src="https://github.com/user-attachments/assets/5f7c3290-98c5-4f13-811d-bbb770fae785" />




 **For Game Manager:**

<img width="600" height="543" alt="Screenshot_20260613_003436_Continuum Explorer" src="https://github.com/user-attachments/assets/8737fec1-29de-49f4-8799-307f7d157e98" />


After pressing the button opens Android own File Manager aka SAF.
From there you can choose directory that isn't otherwise available, like for the game storage or cloud service.
You can find those in righ bar.

<img width="600" height="543" alt="Screenshot_20260613_003452_Files" src="https://github.com/user-attachments/assets/59497bff-f20d-4f4e-bc77-bd8fe3d8f6fc" />


<img width="600" height="543" alt="Screenshot_20260613_003455_Files" src="https://github.com/user-attachments/assets/d4d0df04-dc87-4fb9-8f46-ec81a04ccbfc" />


***


# Adding directory or cloud service and starting FTP server

Press "three dot button" shown like in the picture:


<img width="683" height="587" alt="kuva" src="https://github.com/user-attachments/assets/e196a013-8fa4-48d2-98d0-82de82b0014e" />





It opens menu, where you can add storage or start FTP server:

<img width="683" height="587" alt="Screenshot_20260529_215704_Continuum Explorer" src="https://github.com/user-attachments/assets/8d6b8092-bf2d-480b-99e0-3728714e37c9" />





FTP server uses in default username "admin" and password "admin". Those can be changed in settings menu under "FTP Server Credentials"\
You can add FTP, SFTP, WebDav and SMB network storages, but for using cloud service, you need to add "Add storage" button.
It then opens SAF view, where you navigate to your Google Drive or any other cloud service provider.

**Google Drive doesn't support anymore SAF storage adding, for adding in another way, use round sync from f-droid meanwhile**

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
- Mindustry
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
- The Wreck
- Wreckfest
- Wytchwood
- Zalith Launcher 2

**Emulators:**
- PSP (PPSSPP) (`primary:PPSSPP` and `primary:Documents/Emulator` directories supported.)
- PS1 (DuckStation)
- PS2 (NetherSX2)
- PSVita (Vita3K)
- Dolphin Emulator
- Suyu
- Nintendo DS (MelonDS) (`primary:Documents/Emulator/DS` and `primary:MelonDS` directories supported.)
- Winlator Cmod (You need to add it from the "`+ Add Storage`" button from "three dot menu" or from "Game Manager" and add storage from SAF menu)



If you want to add container partition to list, then Winlator uses this address:`Winlator:files/imagefs/home`.\
Inside that directory, there is `xuser` or `xuser-xxx` directories that are containers.\
For getting inside partition you need to continue `xuser/.wine/drive_c` directory.



**Unsupported games:**
- Crazy Taxi Classic
- Dead Cells
- Evoland 2 (EGS)
- Heroes and Castles 2
- Hill Climb Racing
- Jet Car Stunt 2
- Limbo
- Machinarium
- Morphite
- Northgard
- Pako 2
- Payback 2
- Plants vs Zombies FREE
- Riptide GP2
- Stellar Wanderer
- Rush Rally 3
- Shell Racing
- Winlator

**Planned support:**
- nthing yet






Full list: [GameSavesManager.kt](https://github.com/johakovi/Continuum-Explorer-Memories/blob/master/app/src/main/java/com/troikoss/continuum_explorer/managers/GameSavesManager.kt)

For sending save files or just manipulating them you can use Game Saves Manager FTP Server (whew... long name for that)
Just long touch or right-click on "Game Saves" icon in library and start FTP server:

<img width="683" height="587" alt="kuva" src="https://github.com/user-attachments/assets/ea893343-c4c5-47e4-af18-12756beae46a" />
