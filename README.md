# Real Rain for X-Plane 12

![Real Rain: rain beading and streaming on a cockpit windshield (illustration)](images/realrain-cover.png)

Makes rain in X-Plane 12 look the way it does from a real cockpit.

**[⬇ Download the latest release](https://github.com/enimri/xplane-realrain-releases/releases/latest)**

## Features
- **No more "Star Wars" rain.** X-Plane's hyperspace rain streaks are hidden while you're in the cockpit, and come back in outside views.
- **Better windshield rain.** Tunes X-Plane 12's own windshield drops, which refract properly and stay hidden behind the window frames:
  - **X-Plane default**: unchanged, for comparison.
  - **Realistic**: drops bead when you're parked, stream back on the takeoff roll and get stripped off in the climb.
  - **Heavy**: Realistic, plus more drops landing.
- **Speed-based airflow.** With Realistic or Heavy, the force that moves drops follows your airspeed (taxi ×1.0, takeoff roll ×1.45, climb ×1.5, cruise ×1.4). It changes smoothly and is capped at ×2.0, which keeps X-Plane's drop simulation stable.
- **Settings window** (Plugins › Real Rain › Settings window...): live airspeed, rain and airflow at the top, one-click presets, ON/OFF switches, and sliders for the speed curve (the point you're at is marked **NOW**). A fold-away fine-tune section covers drop size, drops landing, rain amount, airflow, friction, streak threshold and refraction. **Save** writes everything to `RealRain.ini`.
- **Settings per aircraft.** Click **Use own settings for this aircraft** and the windshield preset, speed-based airflow, speed curve and fine-tune are kept for that aircraft, then loaded automatically whenever you fly it (for example one setup for the ToLiSS, another for a GA aircraft). Every other aircraft uses the default settings; **Back to default settings** removes an aircraft's own settings.
- **Raindrop splashes on the ground:** small crowns of water and expanding ripples around the camera while it rains, with a density slider.
- **Outside rain visibility** and **wheel spray** sliders, to make X-Plane's falling rain and the spray from your wheels stronger or weaker in outside views.
- **Windows, macOS (Intel and Apple Silicon) and Linux.**
- X-Plane's own values are restored when you quit or turn the plugin off.

Windshield drops show on aircraft that support X-Plane 12 rain (for example ToLiSS), and only while rain is actually falling on the aircraft.

## Install
1. Download `RealRain-vX.Y.Z.zip` from [Releases](https://github.com/enimri/xplane-realrain-releases/releases).
2. Unzip it into `X-Plane 12/Resources/plugins/`, so you get:
   ```
   plugins/RealRain/64/win.xpl   (Windows)
   plugins/RealRain/64/mac.xpl   (macOS, Intel and Apple Silicon)
   plugins/RealRain/64/lin.xpl   (Linux)
   plugins/RealRain/RealRain.ini
   plugins/RealRain/skunkcrafts_updater.cfg
   ```
   X-Plane picks the right one for your system automatically.

## Updates
Real Rain works with the **[Skunkcrafts Updater](https://forums.x-plane.org/index.php?/forums/topic/292710-skunkcrafts-updater-standalone-client/)**. After installing, it shows up there and updates itself. Your `RealRain.ini` settings are never overwritten by an update.

## Changelog
See [WHATSNEW.txt](skunkcrafts/RealRain/WHATSNEW.txt).
