<h1>NinjaOS v3.0 - Custom Operating System (USB Bootable)</h1><h2>Overview</h2><p>NinjaOS is a complete custom operating system built from scratch, featuring a graphical user interface, animated boot screen, multiple applications, custom file formats, WiFi/Bluetooth support, a custom web browser, media player, and video editor. <strong>Fully portable — boot from USB with no installation needed.</strong> Now with <strong>WiFi &amp; Bluetooth</strong>, <strong>NinjaBrowser</strong>, <strong>NinjaPlayer</strong>, and <strong>Video Editor</strong> with .njv support!</p><h2>🎬 Boot Animation</h2><p>NinjaOS features an epic multi-phase boot animation:</p><ol> <li><strong>Fade In</strong> — Stars emerge from darkness as the title fades in</li> <li><strong>Spinning Logo</strong> — Dual rotating rings with glowing particles orbit around the NJ logo</li> <li><strong>Wave Effects</strong> — Animated gradient waves ripple across the screen</li> <li><strong>Loading Bar</strong> — Gradient progress bar with percentage counter and loading messages</li> <li><strong>Particle Trail</strong> — Blue particles stream from the progress bar edge</li> <li><strong>Spinning Dots</strong> — Animated loading indicator</li> <li><strong>Flash Transition</strong> — White flash + fade to desktop</li> </ol><h2>🔌 USB Boot (No Installation!)</h2><h3>Linux</h3><pre><code class="language-bash"># Quick flash to USB (replace sdX with your device)
sudo dd if=ninjaos-usb.img of=/dev/sdX bs=4M status=progress conv=fsync

# Or use the flash script:
./flash-usb.sh
</code></pre><h3>Windows</h3><pre><code class="language-cmd"># Use Rufus (https://rufus.ie) or balenaEtcher
# Select ninjaos-usb.img and flash to USB drive
</code></pre><h3>macOS</h3><pre><code class="language-bash">diskutil list                    # Find your USB device
diskutil unmountDisk /dev/diskN  # Unmount it
sudo dd if=ninjaos-usb.img of=/dev/diskN bs=4m
diskutil eject /dev/diskN
</code></pre><p>Then reboot, enter BIOS boot menu (F12/F8/Esc), and select USB boot!</p><h2>Features</h2><h3>Core System</h3><ul> <li><strong>Custom 32-bit x86 Kernel</strong> — Written from scratch in C and Assembly</li> <li><strong>Multiboot Compliant</strong> — Boots via GRUB from USB, CD, or HDD</li> <li><strong>Protected Mode</strong> — 32-bit with GDT and IDT</li> <li><strong>VBE Graphics</strong> — 1024x768x32bpp framebuffer</li> <li><strong>PS/2 Mouse &amp; Keyboard</strong> — Full support with cursor</li> <li><strong>Memory Management</strong> — Kernel allocator with 4MB pool</li> <li><strong>WiFi &amp; Bluetooth</strong> — Simulated wireless networking with scan, connect, and pair</li> </ul><h3>Animated Boot Screen</h3><ul> <li>Multi-phase animation with trig-based spinning</li> <li>Particle system (200 particles with gravity and fade)</li> <li>Animated gradient waves</li> <li>Progress bar with glow effect and percentage</li> <li>Starfield background</li> <li>White flash + fade-to-desktop transition</li> </ul><h3>GUI System</h3><ul> <li><strong>Window Manager</strong> — Draggable windows with title bars</li> <li><strong>Taskbar</strong> — Start menu, running apps, clock</li> <li><strong>6 Wallpapers</strong> — Gradient, Starfield, Sunset, Abstract, Matrix, Solid</li> <li><strong>4 Themes</strong> — NinjaOS Dark, Ocean, Sunset, Hacker</li> <li><strong>Mouse Cursor</strong> — Custom arrow cursor</li> </ul><h3>13 Built-in Applications</h3><table class="e-rte-table"> <thead> <tr> <th>App</th> <th>Description</th> </tr> </thead> <tbody><tr> <td>📝 Notepad</td> <td>Text editor with .ndoc format, cursor, scrolling</td> </tr> <tr> <td>🔢 Calculator</td> <td>+, −, ×, ÷ with display and buttons</td> </tr> <tr> <td>📁 File Manager</td> <td>Browse simulated filesystem</td> </tr> <tr> <td>💻 Terminal</td> <td>Enhanced command line with 20+ OS control commands</td> </tr> <tr> <td>🎨 Paint</td> <td>Pen, Line, Rectangle, Circle + 10 colors</td> </tr> <tr> <td>🕐 Clock</td> <td>Analog + digital clock</td> </tr> <tr> <td>⚙️ Settings</td> <td>Wallpaper, theme, About system</td> </tr> <tr> <td>ℹ️ About</td> <td>System information</td> </tr> <tr> <td>🔨 App Builder</td> <td>Visual app creator — drag &amp; drop UI, actions, .njs export</td> </tr> <tr> <td>▶️ NJS Runtime</td> <td>Run .njs apps created with App Builder</td> </tr> <tr> <td>🌐 <strong>NinjaBrowser</strong></td> <td><strong>Custom web browser with URL bar, bookmarks, and pages</strong></td> </tr> <tr> <td>🎵 <strong>NinjaPlayer</strong></td> <td><strong>Media player with visualizer — WAV/MP3/MP4/.nja/.njv</strong></td> </tr> <tr> <td>🎬 <strong>Video Editor</strong></td> <td><strong>Timeline editor with tracks, effects, .njv read/write</strong></td> </tr> </tbody></table><h3>💻 Enhanced Terminal (20+ Commands)</h3><p>The terminal now controls the entire OS:</p><table class="e-rte-table"> <thead> <tr> <th>Command</th> <th>Description</th> </tr> </thead> <tbody><tr> <td><code>help</code></td> <td>Show all commands</td> </tr> <tr> <td><code>ver</code></td> <td>OS version info</td> </tr> <tr> <td><code>ls</code></td> <td>List files</td> </tr> <tr> <td><code>cls</code> / <code>clear</code></td> <td>Clear screen</td> </tr> <tr> <td><code>echo &lt;text&gt;</code></td> <td>Print text</td> </tr> <tr> <td><code>date</code></td> <td>Show current time</td> </tr> <tr> <td><code>about</code></td> <td>About NinjaOS</td> </tr> <tr> <td><code>sysinfo</code></td> <td>System information</td> </tr> <tr> <td><code>wallpaper N</code></td> <td>Set wallpaper (0-5)</td> </tr> <tr> <td><code>theme N</code></td> <td>Set theme (0-3)</td> </tr> <tr> <td><code>open &lt;app&gt;</code></td> <td>Open any application</td> </tr> <tr> <td><code>kill &lt;id&gt;</code></td> <td>Close window by ID</td> </tr> <tr> <td><code>list</code></td> <td>List open windows</td> </tr> <tr> <td><code>wifi scan</code></td> <td>Scan for WiFi networks</td> </tr> <tr> <td><code>wifi on/off</code></td> <td>Enable/disable WiFi</td> </tr> <tr> <td><code>wifi connect &lt;ssid&gt;</code></td> <td>Connect to WiFi</td> </tr> <tr> <td><code>bt scan</code></td> <td>Scan Bluetooth devices</td> </tr> <tr> <td><code>bt on/off</code></td> <td>Enable/disable Bluetooth</td> </tr> <tr> <td><code>bt pair &lt;device&gt;</code></td> <td>Pair Bluetooth device</td> </tr> <tr> <td><code>netstat</code></td> <td>Network status</td> </tr> <tr> <td><code>browse &lt;url&gt;</code></td> <td>Open browser at URL</td> </tr> <tr> <td><code>play &lt;file&gt;</code></td> <td>Play media file</td> </tr> <tr> <td><code>volume &lt;0-100&gt;</code></td> <td>Set volume</td> </tr> <tr> <td><code>reboot</code></td> <td>Reboot system</td> </tr> </tbody></table><p>The terminal also shows a WiFi/Bluetooth status bar at the top showing current connection state.</p><h3>🌐 NinjaBrowser — Custom Web Browser</h3><p>A full web browser built into NinjaOS with:</p><ul> <li><strong>URL Address Bar</strong> — Type URLs and press Enter to navigate</li> <li><strong>Navigation Buttons</strong> — Back, Home, Refresh, Go</li> <li><strong>Bookmark Bar</strong> — Quick access to 5 bookmarked pages</li> <li><strong>Simulated Pages</strong> — Home, About, Apps, News, Files, Settings</li> <li><strong>Protocol Highlighting</strong> — URL colored by component (protocol/path)</li> <li><strong>404 Page</strong> — Custom not-found page with suggestions</li> <li><strong>Auto-Complete</strong> — Tab key completes ninjaos:// URLs</li> <li><strong>Keyboard Navigation</strong> — Arrow keys scroll, Enter navigates</li> </ul><h3>🎵 NinjaPlayer — Media Player</h3><p>Plays audio and video with visualization:</p><ul> <li><strong>Supported Formats</strong> — .nja (NinjaOS Audio), .njv (NinjaOS Video), .wav, .mp3, .mp4</li> <li><strong>3 Visualizer Modes</strong> — Waveform, Bar Equalizer, Circle Rings</li> <li><strong>Video Playback</strong> — Simulated video display with animated content</li> <li><strong>Playlist</strong> — 10 media files with track selection (keys 1-9)</li> <li><strong>Controls</strong> — Play/Pause, Next, Previous, Stop, Volume</li> <li><strong>Progress Bar</strong> — Seek by clicking, time display</li> <li><strong>Now Playing Info</strong> — Title, artist, filename, play state</li> </ul><h3>🎬 Video Editor — .njv Project Editor</h3><p>Full timeline-based video editor:</p><ul> <li><strong>Timeline</strong> — Frame-based timeline with ruler marks and zoom</li> <li><strong>Multi-Track</strong> — Up to 8 tracks (Video, Audio, Subtitle, Effect)</li> <li><strong>Clip Display</strong> — Colored track clips with waveform on audio</li> <li><strong>Playhead</strong> — Red playhead for current position, play preview</li> <li><strong>Effects</strong> — 6 effect types: Fade In, Blur, Grayscale, Sepia, Invert, Brightness</li> <li><strong>Add/Delete Effects</strong> — Add effects at timeline position, delete selected</li> <li><strong>Add Tracks</strong> — Add new tracks to the project</li> <li><strong>Tools</strong> — Select, Cut, Split tools</li> <li><strong>Project Info</strong> — Resolution, frame count, duration, codec display</li> <li><strong>New Project Dialog</strong> — Create named projects</li> <li><strong>Export Progress</strong> — Save .njv with progress bar</li> <li><strong>.njv Format</strong> — Full read/write support for custom video format</li> </ul><h3>🔨 App Builder — Create Your Own Apps!</h3><p>The App Builder is a full visual development environment inside NinjaOS:</p><p><strong>UI Elements (Drag &amp; Drop):</strong></p><ul> <li>Button — Clickable buttons with customizable colors</li> <li>Label — Text display elements</li> <li>Text Input — Editable text fields</li> <li>Checkbox — Toggle controls with on/off state</li> <li>Rectangle — Colored rectangle shapes</li> <li>Circle — Circular shapes</li> <li>Image — Image placeholder elements</li> </ul><p><strong>Action System (No-Code Logic):</strong></p><ul> <li>SetText — Change text of any element on click/change</li> <li>SetColor — Change colors dynamically</li> <li>Toggle — Toggle checkbox/element state</li> <li>Calc — Simple math operations (+1, -1, etc.)</li> <li>Copy — Copy text between elements</li> </ul><p><strong>App Templates (Quick Start):</strong></p><ul> <li><strong>Hello World</strong> — Label + Button with click action</li> <li><strong>Counter</strong> — Increment/decrement with calculator actions</li> <li><strong>Color Picker</strong> — Buttons that change a rectangle's color</li> </ul><h3>Custom File Formats</h3><table class="e-rte-table"> <thead> <tr> <th>Format</th> <th>Extension</th> <th>Magic</th> <th>Description</th> </tr> </thead> <tbody><tr> <td>NinjaOS Executable</td> <td>.njs</td> <td>NJSF (0x4E4A5346)</td> <td>App Builder output — visual apps with UI + actions</td> </tr> <tr> <td>NinjaOS Document</td> <td>.ndoc</td> <td>NDOC (0x4E444F43)</td> <td>Text documents</td> </tr> <tr> <td>NinjaOS Image</td> <td>.nimg</td> <td>NIMG (0x4E494D47)</td> <td>Image files</td> </tr> <tr> <td>NinjaOS Audio</td> <td>.nja</td> <td>NJAF (0x4E4A4146)</td> <td>Audio files (PCM8/PCM16, mono/stereo)</td> </tr> <tr> <td>NinjaOS Video</td> <td>.njv</td> <td>NJVF (0x4E4A5646)</td> <td>Video files with tracks, effects, multi-codec</td> </tr> </tbody></table><h4>.nja Audio Format Structure</h4><pre><code>Offset  Size    Field
0x00    4       Magic number "NJAF" (0x4E4A4146)
0x04    2       Version (1)
0x06    2       Sample rate (e.g., 44100)
0x08    1       Channels (1=mono, 2=stereo)
0x09    1       Bits per sample (8 or 16)
0x0A    4       Frame count
0x0E    4       Data offset
0x12    32      Title
0x32    32      Artist
0x52    32      Reserved
0x72    ...     Audio data (PCM samples)
</code></pre><h4>.njv Video Format Structure</h4><pre><code>Offset  Size    Field
0x00    4       Magic number "NJVF" (0x4E4A5646)
0x04    2       Version (1)
0x06    2       Flags
0x08    2       Width (default 320)
0x0A    2       Height (default 240)
0x0C    4       Frame rate (fixed-point * 1000, e.g., 30000 = 30fps)
0x10    4       Frame count
0x14    4       Duration (ms)
0x18    32      Title
0x38    32      Author
0x58    1       Track count
0x59    1       Video codec (0=raw, 1=RLE, 2=DPCM)
0x5A    1       Audio codec (0=none, 1=PCM8, 2=PCM16)
0x5B    29      Reserved
0x78    8*N     Track definitions (up to 8)
  +0   1       Type (0=video, 1=audio, 2=subtitle, 3=effect)
  +1   1       Enabled
  +2   32      Name
  +34  4       Start frame
  +38  4       End frame
  +42  4       Color
  +46  1       Opacity
0x78+8*N  16*M  Effect definitions (up to 16)
  +0   1       Type (0=fade, 1=blur, 2=grayscale, 3=sepia, 4=invert, 5=brightness)
  +1   1       Enabled
  +2   4       Start frame
  +6   4       End frame
  +10  2       Intensity (0-1000)
...     ...     Frame data follows
</code></pre><h2>Building</h2><pre><code class="language-bash">sudo apt install gcc-multilib nasm grub-pc-bin grub-common xorriso make
cd ninja-os
make clean &amp;&amp; make

# Run in QEMU:
./run.sh

# Flash to USB:
./flash-usb.sh
</code></pre><h2>Project Structure</h2><pre><code>ninja-os/
├── src/
│   ├── kernel/          entry.asm, main.c, kernel.h, string.c, memory.c, gdt_idt.c, font_data.c
│   ├── drivers/         keyboard.c, mouse.c, framebuffer.c
│   ├── gui/             gui.h, gui_core.c
│   ├── apps/            notepad.c, calculator.c, filemanager.c, settings.c, 
│                        apps_extra.c, appbuilder.c, browser.c, mediaplayer.c, videoeditor.c
│   ├── linker.ld        Linker script
│   └── grub.cfg         GRUB configuration
├── build/
│   ├── ninjaos.iso      Bootable ISO (CD/DVD)
│   └── ninjaos-usb.img  Bootable USB image
├── Makefile
├── run.sh                QEMU run script
├── flash-usb.sh          USB flash script
└── README.md
</code></pre><h2>Technical Specs</h2><ul> <li><strong>Architecture</strong>: x86 32-bit protected mode</li> <li><strong>Boot</strong>: Multiboot via GRUB (USB/CD/HDD)</li> <li><strong>Display</strong>: VBE 1024x768x32bpp</li> <li><strong>Input</strong>: PS/2 keyboard + mouse</li> <li><strong>Networking</strong>: WiFi (scan/connect) + Bluetooth (scan/pair)</li> <li><strong>RAM</strong>: 32MB minimum</li> <li><strong>Image Size</strong>: ~5MB</li> <li><strong>Total Code</strong>: 7,000+ lines</li> <li><strong>Apps</strong>: 13 built-in applications</li> </ul><h2>Version History</h2><ul> <li><strong>v3.0</strong> — WiFi/Bluetooth, NinjaBrowser, NinjaPlayer (WAV/MP3/MP4/NJA/NJV), Video Editor (.njv), enhanced terminal with 20+ commands</li> <li><strong>v2.1</strong> — App Builder with .njs format, NJS Runtime, visual drag-and-drop</li> <li><strong>v2.0</strong> — Boot animation, USB boot, 10 built-in apps</li> <li><strong>v1.0</strong> — Initial release with kernel, GUI, and basic apps</li> </ul><h2>License</h2><p>NinjaOS v3.0 — Created by NinjaTech AI</p>