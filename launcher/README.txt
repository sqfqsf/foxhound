Foxhound 0.8.2.2 — RTX 2060 SUPER root-engine experiment
========================================================

An experimental fork of Foxhound v0.8.2. It contains actual engine-level
changes to the D3D12 submission pipeline and guarded-memory fault path, not
only launcher presets. It contains no game files, title assets, product keys,
or NVIDIA Streamline SDK. Use only with your own legally obtained game files.

Hardware target
---------------
- NVIDIA GeForce RTX 2060 SUPER 8 GB.
- Intel Core i5-9600KF, 6 cores / 6 threads.
- 20 GB physical RAM.
- Windows 10/11 64-bit with a current NVIDIA driver.
- 1080p-class Series S profile, DLSS Performance, frame generation off.

Engine changes in this experimental build
------------------------------------------
1. GPU read-back work can use a dedicated D3D12 copy queue rather than the
   graphics queue. This allows results to be fetched alongside later draw
   submissions instead of sitting behind them.
2. Submission preparation and submission sending can run on separate threads.
   The next submission can be prepared while the previous one is being sent.
   It is enabled only when Foxhound's relay path, send buffers and copy queue
   are all available. If a prerequisite is missing, Foxhound uses its
   original single-threaded path.
3. Guarded-memory write faults use the engine's lock-free opening path by
   default. The existing locked fallback remains for aliases/protection
   transitions that cannot safely use the lock-free path.
4. Copy-back landing uses two worker lanes by default on a six-logical-thread
   CPU instead of the previous serial setting. Larger CPUs scale to at most
   four lanes. Set VICTORY_LAND_THREADS=1 to restore serial landing or choose
   another explicit worker count.

These changes target CPU/GPU overlap, copy-back parallelism and synchronization overhead. They are
not a promise of a 2x FPS increase. They are based on optimization paths
already present in the upstream source but previously opt-in; this fork
changes their production defaults. They have passed the build's automated
tests only when the corresponding workflow reports success. They have not
yet been benchmarked against the official build on the target PC.

Rollback switches
-----------------
The launcher F1 menu's Further switches field accepts one NAME=value per
line. To disable any experimental path:
- VICTORY_SUBMIT_SPLIT=0
- VICTORY_RELAY_COPY=0
- VICTORY_FAULT_UNLOCKED=0

Remove the lines or set them to 0 and restart the game to return those paths
to their previous defaults. If the game crashes, shows corrupted frames or
has worse frame pacing, disable the switches one at a time and report the
newest log from:
%LOCALAPPDATA%\foxhound-rtx2060s\logs

Recommended graphics settings
------------------------------
- Resolution: 1080p class, Series S profile.
- DLSS: Performance (50% internal resolution). Requires NVIDIA Streamline
  SDK 2.14.16, obtained separately from NVIDIA.
- Frame Generation: Off (RTX 2060 SUPER does not support DLSS Frame Generation).
- VRAM limit: Auto.
- Texture loading: Auto (all detail). Do not use detail-on-demand as a
  default workaround: it can leave textures blurry or missing.
- Water: No dark patches (faster in water scenes, but darker/bluer water).
- Frame-rate target: game's own 30 fps. Choosing 40/60 does not make the
  compatibility layer render that quickly.
- Process priority: Normal.

Memory limitations
------------------
The project documents approximately 52 GB of combined RAM and page-file
commit capacity for its tested workload. This PC has 20 GB of physical RAM,
so the launcher may warn unless Windows has enough page-file commit capacity.
A page file is only an allocation limit; it does not replace physical RAM or
directly improve FPS. Paging heavily to the HDD can make frame pacing worse.
Keep the Windows page file enabled, but do not expect it to create RAM.

Performance reference and expectations
---------------------------------------
A community 57-minute RTX 2060 SUPER test with an i5-10600K and 32 GB RAM
reported 11.76 warm average rendered FPS and 10.21 FPS in heavy scenes on
Series S / DLSS Performance / Frame Generation off. That CPU and RAM
configuration are stronger than this PC. This is a reference, not a promise
for this experimental build. A 2x improvement has not been demonstrated.

Start
-----
1. Extract this ZIP into a new folder. Keep Foxhound.exe and victory.exe
   together. Do not overwrite the official installation.
2. Start Foxhound.exe. Windows may warn that the unsigned programs are from
   an unknown publisher; verify the archive came from the intended build.
3. Choose the folder containing your own game executable.
4. Check the settings above and press Play. Set the Streamline folder in the
   launcher if DLSS is unavailable.
5. First launch translates shaders and compiles pipelines. Some scene
   compilation can cause temporary slowdowns or missing objects.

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
