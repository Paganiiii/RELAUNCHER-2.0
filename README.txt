RELAUNCH - README
=================

WHAT IT IS
RELAUNCH is a game launcher with a PlayStation 5-style interface. It keeps all
your games in one place: normal programs, plus Steam and Epic games through
their launcher links.

GETTING STARTED
1. Extract RELAUNCH.zip and run RELAUNCH.exe.
2. If Windows SmartScreen warns you, click "More info", then "Run anyway".
   The warning appears because the file is unsigned.
3. It needs Microsoft Edge WebView2, which is already installed on most
   Windows 10 and 11 PCs.
4. On the first run, create a profile: enter a name, pick an avatar and colour,
   and optionally set a 4-digit PIN. After that it signs you in automatically,
   unless your profile has a PIN.

ADDING GAMES
- Press N, or click the + button.
- Program file: browse to the game's .exe. You can add launch options such as
  -windowed.
- Launcher link:
    Steam: steam://rungameid/APPID
    Epic:  com.epicgames.launcher://apps/NAME?action=launch&silent=true
- You can also add a cover image.
- You can drag a game's .exe onto the window to start adding it.

CONTROLS
Action          Keyboard        Gamepad
--------------  --------------  -------------------
Move            Arrow keys      D-pad or left stick
Select / Play   Enter           A
Back            Esc             B
Favorite        F               X
Search          /               Y
Change sort     O               Select
Switch tab      Q / E           LB / RB
Settings        S               Start
Add game        N               -
Remove game     Delete          -
Fullscreen      F11             -

The mouse works too: click a tile to focus it, click it again to launch. The
scroll wheel moves along the shelf.

SETTINGS
- Users:   edit your profile, switch user, add or remove users, auto sign-in.
- Sound:   sound effects, volume, startup chime.
- Look:    accent colour, animated background, game colour tint, tile size,
           reduce motion, 24-hour clock, fullscreen.
- Library: default sort, start tab, play time display, confirm before removing.
- Controls: key list and whether a controller is detected.

GOOD TO KNOW
- Profiles and settings are saved in the app's WebView2 data (browser cookies),
  not in a file you can see. If you clear WebView2 data, they reset.
- Your game library is stored by the original launcher, so it carries over
  from the old version.
- The PIN is a casual lock. It keeps out family and friends, but it is not
  real security.
- The window title and taskbar icon are unchanged from the original.
- The EXE itself could not be run during development, only the interface in a
  test browser. If something looks or behaves wrong, report what you see.
