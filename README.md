# Mighty Mo's Tutorial on Flashing Dell PERC H200 to IT Mode on Dell R410

- Dell R410 freezes when sas2flash.efi is run. Therefore this tutorial covers how to flash it in BIOS mode. 
- Download all the files from this git repo (Dell-R410-PERC-H200.zip).
- Prepare a bootable FreeDOS USB using Rufus or https://www.freedos.org/download/.
- Copy all the files to the USB. Overwriting is not needed.
- Boot into the FreeDOS in BIOS mode.
   - Press F11 to boot into **BIOS** Boot Manager.
   - If F11 shows **UEFI** Boot Manager, first press F2 to go to System Settigns > BOOT Settings > Boot Mode. Change from **UEFI** to **BIOS**.
- Once in FreeDOS, use the following commands to flash the 3 firmwares in succession. A Restart is required between the first two to ensure that card is running the new firmware before the next firmware can be flashed on to it.
  - `sas2flsh -c 0 -list`                (record SAS Address first **VERY IMPORTANT**)
  - `sas2flsh -c 0 -o -e 6`
  - `sas2flsh -c 0 -f 6gbpsas.fw`        -> restart into FreeDOS
  - `sas2flsh -c 0 -o -fwall 2118p7.bin` -> restart into FreeDOS                                                                                                      
  - `ss2flsh -c 0 -f 2118it.bin`         (ss2flsh is used instead of sas2flash as ss2flash comes from p20 firmware zip and both have to match to avoid program from crashing)                                                  
  - `ss2flsh -c 0 -b mptsas2.rom`                                                                                                                               
  - `ss2flsh -c 0 -list`                (verify SAS Address isn't all zeros;                                                                                    
                                          if it is: sas2flsh -c 0 -a <saved-address-without-hyphens>)
- After flashing each firmware, lookout for "Firmware Flash Successful!" message.
- Once done, during boot you should see MPTSAS2 BIOS load on H200 instead of whatever garbage Dell had.
