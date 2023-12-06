This is a workstation. You may or may not be working at this particular station, but the general layout is the same for all of them.

[insert picture]

This is MSTOP. This program is how we control the instruments. If you don't understand anything that comes after this, that's fine but remember that if you want to operate the GC/MS, it all starts from here. Do _not_ touch the other two for now unless specifically told to.

[insert picture]

This is the autosampler. This is where samples get loaded for analysis. The autosampler grabs vials sequentially. There are 51 spaces in the autosampler tray, and it restarts from 1 when it hits the end. For almost all of the autosamplers, it'll go from 1-51, but a few of them are set up to only use specific rows on the tray.

[insert picture]

This is the control panel for the autosampler. The most basic ones you should know about are Auto, Pause/Stop, and Enter.
* **Auto:** You press this when you want to start the autosampler. You only need to press this if the autosampler was reset (it'll say Archon ### or something).
* **Pause/Stop:** Press this once if you want the autosampler to stop after the current run. There will be a S in the top right corner of the screen on the Archon. ONLY PRESS IT ONCE IF YOU WANT TO PAUSE THE AUTOSAMPLER. If you press it twice the autosampler will reset _immediately_. It will **not** finish whatever it's currently doing, so be careful when doing this.
* **Enter:** Pressing this when the autosampler is running will cause it to skip to the next step. You also press it when you want to select an option on the Archon screen, or when the autosampler is paused and you want to resume the sequence.

[insert picture]

This is the concentrator. You'll be working with either one of these two types. It's a good idea to get familiarized with operating both of them because you may need to work on an instrument that uses either of these concentrators. When the autosampler purges a sample, the sample is transported to the concentrator so it can be desorbed to the GC/MS. In other words, the order for sample analysis is:
1. Autosampler is told that the concentrator is ready to purge (concentrator will say "Purge Ready")
2. Sample that's purging is transported to the concentrator 
3. Computer will issue command for GC/MS to begin data collection
4. When GC/MS is ready for analysis it tells the concentrator to begin desorbing the sample
5. When concentrator finishes desorbing sample, it bakes the trap for ~6 minutes, which then signals to the autosampler that it can proceed to the next vial

The main controls you need to know are Start and Hold (or Pause if you're using the blue one).
* **Start:** Don't press this unless the concentrator is on Hold. If you want to desorb a sample, just load a line into the sequence on the computer and it'll desorb automatically when the GC/MS is ready.
* **Hold:** Pressing this once will stop the concentrator from running. You do this when you need to restart the computer, the MSTOP program, or you don't want to desorb the sample that just purged.