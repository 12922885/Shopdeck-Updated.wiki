If you are here, then you want to setup Shopdeck under a quick setup!

Even if it is "quick", its actually quite long to get it working, especially if you have errors along the way.

But once it works, it works!

You need a hacked 3DS for Shopdeck to work. Follow https://3ds.hacks.guide/ if you don't have one.

Estimated time: 1 to 2 hours (if you're lucky and your wifi dosen't shit itself)
## **IMPORTANT!**
When you will connect to your local Shopdeck server, ALL of your downloaded software from the official Nintendo eShop servers is going to be hidden. To show them again, use [faketik](https://github.com/ihaveamac/faketik/releases/latest/).

Put the .3dsx file inside the "3ds" folder inside your hacked 3DS SD card, then boot your 3DS with the SD card inserted, launch Homebrew Launcher, and launch "faketik".

For US nnids there was an issue where when you downloaded a app the 3ds would send a tax request to calculate tax, but because the server couldn't do it the 3ds crashes with error 007-2001. So to fix it they added a piece of code to calculate tax but for some reason didn't update it in the repo, so I updated it.

If you are using a newer version of linux and get an error saying "this enviorment is externally managed" you need to do this in venv, you can enter venv by doing these commands in your home folder (python3 or python3.xx -m venv venv and source venv/bin/activate)

FYI python3.xx is refering to if you want to use a specific version of python if you have multiple versions of python installed at once like python3.12 or python3.11 etc.

## Requirements
* Charles proxy (https://charlesproxy.com/)
* Git (https://git-scm.com/)
* Python 3.10-3.13 (Because of compatibality issue in versions above 3.14) (https://python.org)
* SciresM's SSL Patch (.ips patch added by Internal Loss) (https://github.com/InternalLoss/3DS-SSL-Patch) (For clarification, the "code.ips" file should replace and/or be renamed "0004013000002F02.ips" because its a patch for the Eshop.) (You can replace the one already there.)
* A linux/unix based terminal (like Ubuntu/Debian and stuff like that) (Macos and WSL for Windows works to! I tested it)

## Special note about the patch/Charles
In order for the ips patch to work, boot into the Luma 3DS menu and turn on "Enable loading external FIRMs and modules" and "Enable game patching" then select save and exit. It should work now. If Charles is recording your PC networking activity, disable "windows proxy" by going to "Proxy", "Proxy Settings", and click on the "windows" tab. You should see "windows proxy", disable it. You should be good now.

## Setup Charles
1. Download ClCert.p12 from https://github.com/InternalLoss/3DS-SSL-Patch.
2. Launch Charles. Click on "Proxy", then on "SSL Proxying Settings", then click on "Enable SSL Proxying" if not enabled by default.
3. In the same window, click on "Add" in the "Include" column. Put * in host, and * in port, like this:
<img width="701" height="527" alt="Screenshot 2026-01-12 183617" src="https://github.com/user-attachments/assets/0ca2f273-dbb0-44a0-b9f6-e07fd7cdd971" />

4. Click on the "Client Certificates" tab. Click on "Create secure store". Put a password of your choice (remember it).
5. Now, click on the "Add" button. Put * in host and in port like before, and your window should look like this:
<img width="705" height="135" alt="Screenshot 2026-01-12 183847" src="https://github.com/user-attachments/assets/a9787232-0310-43ea-95f4-f613acea38a2" />

6. Press "Import P12".
7. Navigate to the path where you put "ClCert.p12", and select it, and click OK.
8. It should ask for a password. Put  "3ds" as the password, and hit OK. Your window should look like this now:
<img width="712" height="517" alt="Screenshot 2026-01-12 184911" src="https://github.com/user-attachments/assets/a02e3fdc-c58c-4f47-b109-0cf86fad0feb" />

9. Press done to finish the setup, then tap done again.

## 3DS Setup
1. Be sure the SSL Patch is installed if not already (https://github.com/InternalLoss/3DS-SSL-Patch)
2. Turn on your 3ds and go to system settings on the Home Menu.
3. Go to Internet Settings, and select your connection
4. Select your connection, and select "change settings"
5. Go to the 2nd page, and select "Proxy Settings"
6. Select Yes, and then select  "Detailed Setup"
7. Put your computer's local IPv4 address as host, and 8888 as the port.
8. Save the connection with updated settings.
9. If you see a pop-up on charles saying that there is a unknown connection, this is your 3DS click allow
10. The connection should succeed, you can now return to home menu. You should see nintendo.net connection pings in charles. (It works!)

If it doesn't work, however, remove the proxy settings, go to the 3DS internet browser, write in the address bar "http://[ip]:8888/", replacing "[ip]" with your local ip address, and you should get the unknown client popup to accept. Finally, go back to connection settings and put your proxy settings back, it should now connect.

If you have issues, however, join this discord server and ask for help in #support: https://discord.com/invite/WHrpZvVgdK

## Shopdeck Setup
1. Open your Linux terminal
2. Launch the following command to clone the repository `git clone https://github.com/12922885/Shopdeck-Updated`.
3. cd Shopdeck-Updated
4. To install dependencies, put the following command: `python3 or python3.xx -m pip install -r requirements.txt` (You will have to install psycopg2 manually because linux sucks, do this command to install the right version "`pip install psycopg2-binary==2.9.9`")
5. Now, let's setup the server. Go to shopdeck/settings.py and start modifying things as your liking. Generate a new key by using https://djecrety.ir/ .
6. Go to the end of the same file. In SOAP_URL, put "ecs.c.shop.nintendowifi.net", and for METADATA_API_URL, put "ninja.ctr.shop.nintendo.net". 
7. Once you've finished making necessary modifications, type python3 or `python3.xx manage.py makemigrations` and `python3 or python3.xx manage.py makemigrations shopdeckdb` to prepare database migration. 
8. Now, to migrate the database: `python3 or python3.xx manage.py migrate`. 
9. Now we need to make development certificates by using Mkcert https://github.com/FiloSottile/mkcert/releases/
10. Cd into the folder of the mkcert program. (usually in \Ubuntu\home\linuxbrew\.linuxbrew\Cellar\mkcert\x.x.x )
11. Execute this command: [mkcert file] [your computer local ip address].
12. It should now generate 2 files in the directory your terminal ([ip].pem file and a [ip]-key.pem file).
13. Move the certificate files to the shopdeck-updated directory.
14. Now, we are going to create your admin account. Create a terminal in the shopdeck-updated directory, and execute: `python3 and python3.xxx manage.py createsuperuser`.
15. Now we are going to start both the servers, in the same terminal type: `python3 or python3.xx manage.py runserver_plus --cert-file [your pem file] --key-file [your pem key file] [your local ip address]:9000`
16. On a new terminal in the shopdeck updated directory type: `flask --app main run --cert [your pem file] --key [your pem key file] -h [your local ip address] -p 8000` . 

**NOTE: If `flask` isn't recognized use `python3.xx -m flask` instead.**

## Configure Charles with Shopdeck
1. If Charles isn't open already, open it.
2. Select to "Tools", "Rewrite" and click on "Enable rewrite".
3. Select "Add".
4. Now, click "Add" in "Location".
5. Put * in all fields, like this:
<img width="527" height="351" alt="Screenshot 2026-01-12 202439" src="https://github.com/user-attachments/assets/80149698-d728-450e-ad31-0098706fc20d" />

6. Click "Add" here:
<img width="508" height="376" alt="Screenshot 2026-01-11 144705" src="https://github.com/user-attachments/assets/db46c1dc-caee-43ea-b897-725bb7dbfeeb" />

You should see a window like this:
<img width="683" height="671" alt="Screenshot 2026-01-12 202826" src="https://github.com/user-attachments/assets/e205e9b9-861c-430e-bbb3-0256d7d665b6" />

7. click on Type, and select URL.
8. In "Match", click on "Value", and put "https://ecs.c.shop.nintendowifi.net/".
9. In "Replace", click on "Value", and put "https://[your local ip address]:8000" 
It should look like this:
<img width="664" height="655" alt="Screenshot 2026-01-11 144800" src="https://github.com/user-attachments/assets/4ff425a9-2fd8-485f-9a9a-8ee79f85218d" />
10. Press done
11. Repeat steps 7-9 but use "https://ninja.ctr.shop.nintendo.net/" and "https://[your local ip address]:9000"
12. It should look like this: 
<img width="665" height="660" alt="Screenshot 2026-01-11 144846" src="https://github.com/user-attachments/assets/2c3ffe9c-2150-492c-ab58-ec5889996edf" />

13. Press ok.
14. press ok again.

## So Close!!
You need to setup your 3DS in the admin panel,you can do this by going to https://[ip]:9000/admin/ and log into your admin usr. Connect to your server by opening the eshop, it should say "your information has been updated, the nintendo eshop will now restart" that means its connected! Now in your admin panel select users, select your user, and in the linked ds line find your 3ds and select it.

## You're Done!
You are now done with this guide, if you are having issues with the eshop check the FAQ page in this wiki. Or go to the Shopdeck discord server in #support ( https://discord.com/invite/WHrpZvVgdK )