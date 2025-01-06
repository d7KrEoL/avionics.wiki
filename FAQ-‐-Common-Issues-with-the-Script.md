# Possible Issues / Frequently Asked Questions

[<-Table of Contents](Home)

- **Q:** When switching to the camera ````/swcam```` the game goes into Loading / zoom doesn’t work
  
  - This is most likely related to the incorrectly configured ````ZoomFix```` (````camera zoom speed```). Possible solutions:

     - **A.** If the game goes into Loading, try increasing the camera zoom speed value in the main menu of the script (safe values start from 100)

     - **B.** If zoom doesn’t work, try decreasing the camera zoom speed value in the main menu of the script

     - **C.** If the game goes into Loading immediately after you enter an aircraft, try changing the value of ````ZoomFix```` in the file ````GTA/moonloader/config/avionics.ini```` to ````1000````

- **Q:** The main menu does not open
  
  - You might have changed the hotkey for opening the menu. Set the parameter "````OpenMenuKey````" in the file ````GTA/moonloader/config/avionics.ini```` to ````52```` and re-enter the menu

- **Q:** Where can I find the values for resetting the hotkeys in the configuration file ````GTA/moonloader/config/avionics.ini````?

  - ````OpenMenuKey=52```` - key "````4````"
  - ````NextWPTKey=221```` - key "````]````"
  - ````PrevWPTKey=219```` - key "````[````"
  - ````PrevModeKey=49```` - key "````1````"
  - ````NextModeKey=51```` - key "````3````"
  - ````DropLockKey=8```` - key "````Backspace````"
 
- **Q:** I want to turn off the notification sounds / my voice informer notifications are not working

  - **A.** To turn off the sounds, press the ````ESC```` key ````(open the main menu) -> settings -> sound -> reduce the radio volume```` (radio volume, not the game effects volume)
  - **B.** To enable the sounds, increase the radio volume in the game

- **Q:** The script crashed for some reason, can I restart it without re-entering the game?

  - For this, the standard script ````reload_all.lua```` by ````FYP```` must be installed. It is automatically installed in the moonloader library if you confirm the "````Scripts````" option on the initial installer page.
    If this script is installed, use the key combination "````LCTRL````+````R````" to reload all scripts.
    If the script is not installed, you can add it manually. To do this, **before entering the game**, create a file named ````reload_all.lua```` in the ````moonloader```` folder, open it, and paste the following code:

    ````
    script_name('ML-ReloadAll')
    script_author('FYP')
    script_description('Press Ctrl + R to reload all lua scripts. Also can be used to load new added scripts')
    if script_properties then
    	script_properties('work-in-pause', 'forced-reloading-only')
    end
    
    
    --- Main
    function main()
      while true do
    	wait(40)
    	if isKeyDown(17) and isKeyDown(82) then -- CTRL+R
    		while isKeyDown(17) and isKeyDown(82) do wait(80) end
    		reloadScripts()
    	end
      end
    end
    ````

    Save the file. Now, after entering the game, you will be able to restart scripts in case of a crash with an error.

- **Q:** I want to report a problem / bug / suggest an idea for script development. How can I do that?
  - You can write all your suggestions on the [Discord server of the author](https://discord.gg/QSKkNhZrTh), in the Avionics script section. You can also write any questions there or in [personal messages on VK](https://vk.com/d7kreol)
