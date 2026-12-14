Hey, I want my own patch for WeatherMaster that allows for WeatherMaster to Broadcast it's data (App broadcast) to Niagara Launcher and a patch for Niagara Launcher to make Niagara Launcher receive this data. Niagara Launcher pulls the data manually when the agenda is tapped. And WeatherMaster pushes changes on every refresh (background worker/in app), and every time location updates in Weather Master, and in these cases Niagara Launcher will automatically pull. Both apps will communicate via AIDL.

This patch is derivative of a patch implementation for another weather app (Breezy Weather). The git patch for the changes that were made to Niagara Launcher is attached.

Both patches should be built to apply cleanly on Any, so the apps can get updates. It's a targeted patch on both, so that should be achievable. 

Attached is a snapshot of my GitHub repo, the latest. Your only job is to create a git patch that creates the morphe patches requested on my local copy repo with will be pushed to GitHub, and Actions can build a corresponding .mpp. I'm developing on Android (Termux); .patch files go to the Download folder on Android, so the final git apply paste block provided should use the Download folder.

Useful information:
Niagara launcher's internal icon set:
thunderstorm
light rain
moderate rain
heavy rain
snow
sleet
windy
fog
clear
few clouds
broken clouds
overcast