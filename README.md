![Jedi Fallen Order Traversal Stutter Fix](assets/cover.png)

**English** | [Português](README.pt-BR.md)

# Jedi Fallen Order Traversal Stutter Fix

A mod that reduces traversal stutter in **Star Wars Jedi: Fallen Order** on PC: the hitches you feel when you walk into a new area.

**[Download the latest version](../../releases/latest)** (`JFOStreamFix_2.0.2.zip`)

> **Minimum requirement: a CPU with 4 cores**, and 64-bit Windows 10 or 11. With 2 cores the game does not get past its first loading.

## What it does

- Spreads the work of entering a new area over several frames. That work is what causes the traversal hitches.
- Runs the game's memory cleanup while the game is only waiting for the picture.
- Limits the frame rate precisely. By default it follows your screen's refresh rate. On 100 to 146 Hz screens it stays 5% below (114 fps at 120 Hz, 137 fps at 144 Hz), to keep the game inside the G-Sync/FreeSync range.
- Shortens the black screen when you continue a save or respawn, and skips the intro videos.

It does not change the graphics quality you chose in the game. The game's original files are not modified. It adds its files next to the game's exe and a marked block of settings to the game's `Engine.ini`, and the uninstaller removes both.

## Recommended: use it with SCSKiller

The game has two kinds of stutter, and each tool handles one:

| Stutter | Tool |
|---|---|
| Entering new areas (traversal) | This mod |
| Shaders compiling during play | [SCSKiller](https://github.com/BlueHeisenberg/SCSKiller) |

SCSKiller is a free program by BlueHeisenberg that compiles the game's shaders before you play. This is a DirectX 11 game, and SCSKiller supports DirectX 11 **only on NVIDIA cards**.

1. Download SCSKiller only from its [official page](https://github.com/BlueHeisenberg/SCSKiller/releases/latest).
2. With the game closed, open SCSKiller, add Star Wars Jedi: Fallen Order to the queue and press **Compile**.
3. Play as usual. Compile again after a graphics driver update.

If you turn on SCSKiller's **Record** option, turn it off when you are done. If you get a problem with both active, set `GpuBufferPool=0` in `JFOStreamFix.ini`.

## Tutorial

### Install

1. Close the game.
2. Download `JFOStreamFix_2.0.2.zip` from [Releases](../../releases/latest) and extract the whole zip to any folder.
3. Open `INSTALAR.bat` ("install" in Portuguese). It looks for the game by itself. If it cannot find it, paste the path of the folder that contains `starwarsjedifallenorder.exe`. It ends with `SwGame\Binaries\Win64`.
4. Start the game as usual.

**By hand:** copy `dsound.dll`, `JFOStreamFix.ini`, `JFOStreamFix_cvars.txt` and `JFOStreamFix_gpupool_jogo.txt` to the game's `SwGame\Binaries\Win64` folder. In Steam, right-click the game > Manage > Browse local files to find it.

If another mod already uses a `dsound.dll`, only one of them can be active. The installer keeps a copy of the other one and puts it back when you uninstall.

### Check that it works

After you start the game, `JFOStreamFix.log` appears in `SwGame\Binaries\Win64`. Its first line says `JFOStreamFix 2.0.2 loaded`.

### Set the frame rate

- Turn off any other fps limiter (RivaTuner, Special K or the graphics driver).
- Set the game's own limit to the value you want or higher. The lower of the two limits applies.

### Settings

Open `JFOStreamFix.ini` in Notepad. It is read each time the game starts.

| Setting | What it does |
|---|---|
| `FrameLimit=-1` | `-1` automatic, `0` off, or the number you want, such as `60` |
| `IntroMaxSeconds=0` | `-1` shows the intro videos again |
| `BlackScreenAfterLoading=1.5` | Seconds of black screen after loading. Raise it if something looks unfinished after respawning. |
| `AsyncLoadingThread=1` | Set to `0` if the game freezes while loading |

### Uninstall

Close the game and open `DESINSTALAR.bat` ("uninstall").

## How it was done

The mod is a `dsound.dll` that the game loads by itself. It works in memory, on the running game, and it checks the game's code before changing anything. The hitches were measured frame by frame to find what the game was doing in each one. These were the causes and what was done about each:

| What caused the hitch | What the mod does |
|---|---|
| Parts of an area turned on and off all in one frame | Gives this work a time limit per frame, and leaves what does not fit for the next frames |
| Hundreds of textures, meshes and shaders sent to the graphics card at once | Sends a limited number per frame, and creates new textures one at a time |
| Video buffers created at the moment the area appears | Keeps a stock of buffers ready, sized to your card's memory, and refills it in calm frames |
| Unreal's memory cleanup stopping the game in the middle of play | Moves it to the end of the frame, when the game is only waiting, and joins cleanups that come one after another |
| Large blocks of memory returned to Windows | Frees them on a separate thread |
| Shaders unpacked and cloth prepared again every time | Unpacks shaders in the background, and reuses shaders and cloth that are already prepared |
| Game files loaded by the same thread that runs the game | Uses the engine's own separate loading thread |
| Frames delivered at uneven times | Holds each frame until its exact time, and lets the game work up to one frame ahead so that a slow frame can be made up for |
| About 6 seconds of black screen after the area had already loaded | Cuts it to 1.5 seconds |

Working one frame ahead costs a few milliseconds of controller response. Set `FrameHeadStart=0` in `JFOStreamFix.ini` to turn it off.

**Measured result:** 2 minutes walking around Bogano at 144 fps on the PC described below. A normal frame takes 6.9 ms. Of 17,278 frames, 11 took 9 ms or more, and the slowest took 15.7 ms. This is a single session, and your results will depend on your PC.

## What to expect

Smaller and fewer hitches, not zero. Some remain right after loading a save and when you respawn.

## Tested on

One PC: Ryzen 7 9800X3D, RTX 5090, Windows 11, Steam version. Weaker PCs were only simulated on that same machine, with 4 processors and limits of 60, 114 and 137 fps. Other graphics cards, the EA version and Linux have not been tested. On another version of the game, each part that does not recognize the code stays off.

## Something went wrong?

Uninstall it, then open an [issue](../../issues) with your PC's specs and the `JFOStreamFix.log` file. Copy the log **before** you uninstall, because the uninstaller deletes it.

---

Unofficial fan mod. Not affiliated with or endorsed by Electronic Arts, Respawn Entertainment or Lucasfilm. It contains no game files.
