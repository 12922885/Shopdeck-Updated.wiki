When you will connect to your local Shopdeck server, ALL of your downloaded software from the official Nintendo eShop servers is going to be hidden. To show them again, use [faketik](https://github.com/ihaveamac/faketik/releases/latest/).

Put the .3dsx file inside the "3ds" folder inside your hacked 3DS SD card, then boot your 3DS with the SD card inserted, launch Homebrew Launcher, and launch "faketik".

For US nnids there was an issue where when you downloaded a app the 3ds would send a tax request to calculate tax, but because the server couldn't do it the 3ds crashes with error 007-2001. So to fix it they added a piece of code to calculate tax but for some reason didn't update it in the repo, so I updated it.

If you are using a newer version of linux and get an error saying "this enviorment is externally managed" you need to do this in venv, you can enter venv by doing these commands in your home folder (python3 or python3.xx -m venv venv and source venv/bin/activate)