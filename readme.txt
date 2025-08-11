chrome-calendar.desktop and unclutter.desktop go in ~/.config/autostart (better) or /etc/xdg/autostart (if necessary)

Make sure chrome and unclutter are installed:

sudo apt-get update
sudo apt-get install chromium unclutter

nightly-restart.timer and nightly-restart.service go in /etc/systemd/system/

Afterwards, enable and start the timer with:

sudo systemctl daemon-reload
sudo systemctl enable nightly-restart.timer
sudo systemctl start nightly-restart.timer

Restart the computer and it should auto-start chromium.