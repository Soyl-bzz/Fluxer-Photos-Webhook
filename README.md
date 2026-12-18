# Fluxer-Photos-Webhook
Basic program to use Fluxer's webhooks to send images automatically to whatever channel you have a webhook for, from whichever folder you choose. Created to auto-upload VRChat screenshots to a server.

<img width="642" height="652" alt="image" src="https://github.com/user-attachments/assets/92e0939d-6f5b-4e80-9924-5a946fbf02f5" />

Can be used in a terminal, or with a GUI as shown. 100% Claudeslop.

If you need to change the webhook at some point, do one of the following:

1, Re-run setup 

With the exe: open a Command Prompt or PowerShell in the folder and run vrchat-webhook.exe --setup. With the Python script it's python vrchat_webhook.py --setup.
Paste the new URL when asked. The other questions (folder, display name, message) show your current values in brackets, so press Enter to keep each one.
It starts watching right after setup, so press Ctrl+C when you're done, or leave it running.

2. Edit the config file

Press Win+R, type %APPDATA%\vrchat-webhook, and press Enter.
Open config.json in Notepad and replace the value of "webhook_url".
Save it.

The script re-reads config.json every couple of seconds, so a running vrchat-webhook-silent.exe picks up the new URL without a restart.

Your list of already-posted photos is kept separately in uploaded.txt, so changing the webhook won't re-upload old photos to the new channel. Run --test afterwards to confirm the new URL works.
