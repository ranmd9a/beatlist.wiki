**almost translated by Google**

# New installation

1. Download and run the latest `beatlist.Setup.1.x.x.exe` from the [Release](https://github.com/ranmd9a/beatlist/releases/latest) page.
2. If you get a warning message that "Windows protected your PC", click "More info" and then click the "Run anyway" button.

   - Before executing `beatlist.Setup.1.x.x.exe` downloaded from a location other than the Release page, check the safety with antivirus software.
   - Of course, it is also safer to check if you download from the Release page.

3. Specify the BeatSaber installation directory.

   - If the BeatSaber installation directory is automatically detected and the following screen is displayed, click the [SKIP] button and go to 5th section.

     <p>
       <img src="https://github.com/ranmd9a/beatlist/wiki/images/installation/detected-installation-directory.png" alt="detected installation directory" width="75%"/>
     </p>

   - If the following screen is displayed, click the [SKIP] button.  

     <p>
       <img src="https://github.com/ranmd9a/beatlist/wiki/images/installation/detect-installation-directory-failed.png" alt="detect installation directory failed" width="75%"/>
     </p>

   - If you do not see any of the above, press the gear mark at the bottom left to open the [Settings] screen.

4. Press the folder icon on the right of [Installation path] and specify the BeatSaber installation directory.

    The installation directory is as follows unless you have changed it.

    | Store | Directory |
    | -- | -- |
    | Steam | `C:\Program Files (x86)\Steam\steamapps\common\Beat Saber\`  
    | Oculus (Rift) | `C:\Program Files\Oculus\Software\Software\hyperbolic-magnetism-beat-saber\` |

    - The following instruction uses screen captures when the Steam version is installed in `D:\STEAM\steamapps\common\Beat Saber`.

    <p>
      <img src="https://github.com/ranmd9a/beatlist/wiki/images/installation/select-installation-directory.png" alt="select installation directory" width="75%"/>
    </p>

5. Click the [UPDATE LIBRARY] button.
    <p>
      <img src="https://github.com/ranmd9a/beatlist/wiki/images/installation/before-update-library.png" alt="Before update library" width="75%"/>
    <p>

6. The [Scanner] screen opens, loading songs in the `Beat Saber_Data\CustomLevels` directory and playlists in the `Playlists` directory.
    - It will take some time.
    - While Scan is running, the search button in the lower left corner will be replaced by a rotating arrow.
    - You can continue by pressing the [CONTINUE IN BACKGROUND] button, but it is safer to refrain from moving to other screens until the scan is complete.

    <p>
      <img src="https://github.com/ranmd9a/beatlist/wiki/images/installation/executing-scan.png" alt="Executing scan" width="75%"/>
    <p>

7. After a while, the [Scanner] screen will close and the following screen will appear.

    <p>
      <img src="https://github.com/ranmd9a/beatlist/wiki/images/installation/scan-finished.png" alt="Scan finished" width="75%"/>
    <p>

    | No. | Item | Contents | Remark |
    | -- | -- | -- | -- |
    | 1 | `xx beatmaps loaded.` | Number of songs loaded under the `Beat Saber_Data\CustomLevels` directory | |
    | 2 | `xx playlists loaded.` | Number of playlists loaded under the `Playlists` directory | |
    | 3 | `xxxxx beatmaps are cached.` | Number of successful attempts to retrieve information of songs from beatsaver.com | The song information (about 49,000) around Aug 2021 is loaded in advance to reduce the number of queries to beatsaver.com. |
    | 4 | `x beatmaps are invalid. ?` | Number of invalid songs under the `Beat Saber_Data\CustomLevels` directory | ex. Music data (*.egg) is not included, info.dat is corrupted, etc. |
    | 5 | `x playlist(s) are invalid. ?` | Number of invalid playlists under the `Playlists` directory | ex. Cannot be parsed due to invalid format, playlist title is not set, etc. |
    | 6 | `xx beatmaps inside some playlists are invalid. ?` | Number of songs included in the playlist for which information could not be obtained from beatsaver.com | |
    | 7 | `xx beatsaver cached beatmaps are invalid. ?` | Number of songs under the `Beat Saber_Data\CustomLevels` directory and songs included in the playlist for which the information could not be retrieved from beatsaver.com | ex. The song has removed from beatsaver.com, could not connect to beatsaver.com due to some trouble, etc. |

    -  If there is no applicable item, No.4 to No.7 will not be displayed.

8. When click the question mark for No. 4 to No. 7, the details are displayed.

   ex. No.7
   <p>
      <img src="https://github.com/ranmd9a/beatlist/wiki/images/installation/invalid-beatmaps.png" alt="Invalid beatmaps" width="75%"/>
   </p>

   - `404: Not Found` means that the song does not exist on beatsaver.com (deleted song).
   - `We got rate limited` means that the song information could not be obtained because beatsaver.com was overloaded and inquiries were restricted.

9. Set the following contents as required in [Preferences] section.

   <p>
      <img src="https://github.com/ranmd9a/beatlist/wiki/images/installation/preferences.png" alt="Preferences" width="75%"/>
   </p>

    | Category | Item | Value (bold is the default) | Description |
    | -- | -- | -- | -- |
    | Application | Dark theme | OFF/**ON** | When set to ON, the screen theme will be based on a black color scheme, and when set to OFF, it will be based on a white color scheme. |
    |  | Discord Rich Presence | **OFF**/ON | Use discord's Rich Presence feature to notify that you are currently using beatlist. |
    | Playlists | Playlist export format | Json | The extension when a new playlist is created. Currently only json can be selected. |
    |  | Indent | None/**Space (2)**/Space (4)/Tab | **v1.3.2 or later**<br>Specifies the type of indentation when the playlist is created or saved.<br>If `Space (2)` is specified, two spaces will be used as indentation.<br>If `Space (4)` is specified, four spaces will be used.<br>If `Tab` is specified, tab will be used.<br>If `None` is specified, neither indentation nor line feed will be performed. |
    |  | Disable playlist folder management | **OFF**/ON | **v1.3.7 or later**<br>Specifies whether to show playlists in subfolders of the `Playlists` folder in the beatlist.<br>When turned on, playlists in subfolders will not be displayed.<br>If you disable the folder management in BeatSaber's Playlist Manager plugin, the playlists in the subfolders will not be displayed in BeatSaber even if they are created by beatlist. |
    | Beatsaver | Beatsaver server url | **Beatsaver (https://beatsaver.com/api)**<br>BeatSaberPlus (https://maps.beatsaberplus.com/api/) | A server for retrieving song information. Leave it at the default value of Beatsaver; **if you change it to BeatSaberPlus, it will not work.** |
    | URI | Enable one click open | **OFF**/ON | Configure browser/os to open the corresponding song with the beatlist when the `One-Click` button in beatsaver.com is pressed.<br>**If you enabled OneClick install of ModAssistant, you should be turned off this option.** |
    |  | Automatic URI download | **OFF**/ON| If [Enable one click open] is ON and this item is turned on, the [Beatmap Information] screen will be opened and then the download will be executed automatically. |
    | Accessibility | Show text in difficulty label | **OFF**/ON | On the [Saved Beatmaps] screen etc., the difficulty included in the song is displayed as Easy: Green, Normal: Blue, Hard: Yellow (orange), Expert: Red, Expert +: Purple round icon. But if this option is turned on, the letters "E", "N", "H", "X", and "+" are displayed in the round icon, respectively. |
    |  | Combined mode | **None**/Greyscale | When set to Grayscale, the difficulty icon is displayed in grayscale instead of colors such as green and blue. |

# Upgrade

- If the previously installed version is too old (e.g. v1.1.x), it may be safer to delete the previous data using the procedure described in [Troubleshooting](https://github.com/ranmd9a/beatlist/wiki/Troubleshooting) method 2 in advance.  
  In that case, follow the steps in the previous section for a new installation.

1. Download and run the latest `beatlist.Setup.1.x.x.exe` from the [Release](https://github.com/ranmd9a/beatlist/releases) page.
2. If you get a warning message that "Windows protected your PC", click "More info" and then click the "Run anyway" button.
3. beatlist starts.
