Foxhound 0.8.2.1 — RTX 2060 SUPER profile
===========================================

A low-GPU-load configuration of the Foxhound Xbox Series compatibility layer.
It contains no game files, title assets, product keys, or NVIDIA Streamline SDK.
Use only with your own legally obtained game files.

What this build is configured for
---------------------------------
- NVIDIA GeForce RTX 2060 SUPER 8 GB.
- Windows 10 or 11, 64-bit, with a current NVIDIA driver.
- Default resolution: 1080p class, Series S profile.
- Default upscaling: DLSS Performance (50% internal resolution). DLSS needs
  NVIDIA Streamline SDK 2.14.16, which you obtain separately from NVIDIA.
- Frame Generation: Off. DLSS Frame Generation requires RTX 40-series or later.
- VRAM limit: Auto (Windows' reported budget).
- Texture loading: Auto (all detail).
- Water: No dark patches. This saves GPU work in water scenes, but makes the
  water darker and bluer; change Water back to "With its light" in settings
  to restore the original look.
- Frame-rate target: the game's own 30 fps; setting 40 or 60 does not make
  the layer render that fast.
- Process priority: Normal.

Important memory warning
------------------------
This PC has 20 GB of physical RAM, below the 32 GB used by the project's
published testing. The launcher checks for at least 52 GB of combined RAM and
page-file commit capacity before starting. With 20 GB RAM, that means Windows
needs room for roughly another 32 GB of page file. This is only an allocation
limit: a page file does not replace physical RAM and does not directly improve
FPS. If Windows actively pages to an HDD, stuttering can be severe. Do not
disable the page file.

Performance expectations
------------------------
A community telemetry run on an RTX 2060 SUPER with an i5-10600K, 32 GB RAM,
Series S, DLSS Performance and Frame Generation off measured 11.76 warm
average FPS and 10.21 FPS in heavy scenes (57-minute session). This user's
i5-9600KF and 20 GB RAM are weaker, so 12 FPS cannot be guaranteed; busy
scenes may fall below it. First-run shader/pipeline compilation can also cause
temporary very low frame rates. Later runs reuse the caches.

Start
-----
1. Unpack this ZIP to a folder, preferably on a drive with enough free space.
   Keep Foxhound.exe and victory.exe together.
2. Start Foxhound.exe. Windows may warn that the programs are from an unknown
   publisher because they are unsigned; verify the archive came from the
   intended build before choosing "Run anyway".
3. On first start, choose the folder containing your own game executable.
4. Check the settings shown above, then press Play. If DLSS is unavailable,
   set the Streamline folder in the launcher; the SDK is not included.
5. The first start translates shaders and compiles pipelines. The first time
   a scene is reached, some assets may briefly appear late while pipelines
   are compiled. Later launches should use the saved caches.

While playing
-------------
F1 opens the settings menu. Resolution, DLSS and other options indicate
whether a restart is needed. Keep Frame Generation off on the RTX 2060 SUPER.
Do not use ray tracing/BVH experimental switches.

Where things are
----------------
Settings  %LOCALAPPDATA%\foxhound-rtx2060s\launcher.ini
Logs      %LOCALAPPDATA%\foxhound-rtx2060s\logs
Controls  %LOCALAPPDATA%\foxhound-rtx2060s\controls.txt
Caches    %LOCALAPPDATA%\victory\cache
Saves     %LOCALAPPDATA%\victory\data

This is an unofficial personal fork and is not affiliated with the game
developer, Microsoft/Xbox, NVIDIA, or the original Foxhound maintainer.
The source is GPL-3.0-or-later; see LICENSE and THIRD_PARTY_NOTICES.md.
