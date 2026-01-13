## Legal Stuff
First off, me nor Aftendo or the shopdeck discord server will provide you with copyrighted CIA files. As atleast for me, I don't want Nintendo busting down my door. So only use "backups of games you own" (whatever that means anymore).

## Dencrypting CIA files
Once you get your "totally legally obtained" CIA file you will need to dencrypt it (otherwise you will get 007-6106 when the install finishes),
you can use a online dencrypter or you can use GodMode9 on your 3ds. To dencrypt it put the cia file onto the sd card of your 3ds and go into godmode9, select the file, click "`build decTitleKeys.bin`" , and then you should get the option to decode it to gm9 or inplace, select one and once its finished you can plug the sd card into your computer and move the dencrypted CIA into the Cia-Helper folder in your shopdeck-updated directory for the next step.

## Extracting CIA file
The 3DS eshop doesn't use cia files so we need to extract it. First, make sure your DENCRYPTED CIA file is in the Cia-Helper folder in your shopdeck-updated directory, and you cd into it in your linux terminal. Make sure pyctr is installed (`pip install pyctr`), and use this syntax to extract the cia (python3 or python3.xx ./cia-helper.py ./"cia-file-name").

## Setting Up The Extracted CIA file
In the same terminal you should see something like "cdn/Titleid (create this folder)", create a folder in the cdn folder in your shopdeck-updated directory (make sure the name of the folder is the title id of the app). Then, place the .app and tmd.bin files into it. If you have a ticket you can put it into the folder too. In the admin panel select titles and put in the required information ( should have been shown in the terminal where you did the extraction). The 3DS eshop is very picky, so make sure the ticket isn't already installed on your 3DS. You can check this by going into FBI on your 3DS, and selecting "tickets" and finding it in there. If you did it correctly the app/game should download.