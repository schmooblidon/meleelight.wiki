Stub taken from conversation with Schmoo, please flesh out with details:

1. Get Melee v1.02 in dolphin
2. Turn various gecko codes on
  1. Debug Menu  
`0422D638 38000006`
  2. Greenscreen background  
`04452C70 00FF0000`  
`04453000 00C40000`
  3. Camera fixed on character's base position  
`C2086704 00000005`  
`3CE08045 60E72C6C`  
`80E70000 28070007`  
`40A2000C 38000000`  
`48000008 8003016C`  
`60000000 00000000`  
  4. Disable vfx  
`0405fddc 4e800020`  
  5. Invisible Hitboxes  
`C2009F60 0000000A`  
`80030000 2C190000`  
`41820020 2C190001`  
`41820024 2C190002`  
`41820028 3CA000FF`  
`60A50000 48000024`  
  6. Invisible Hurtboxes  
`C200A264 0000000C`  
`3CC0804D 3FC0FFFF`  
`63DE0000 83BB227C`  
`57BD018D 4182003C`  
`8BBB227A 2C1D0000`  
`41820014 3FC0FF80`  
`63DE0000 83BB19BC`  
`48000010 3FC000FF`  
`63DEFF00 83BB23A0`  
`3C003F80 7C1D0000`  
`40820008 3BDEFFC0`  
`93C636AC 7CBD2B78`  
`60000000 00000000`  
  7. Disable flashing colour overlays (Optional)  
`040BFFD0 4E800020`
3. In game navigate to Vs. then Debug Menu, and start DBLevel to DEVELOP.
4. Start a game with characters of your course, on a stage where all action states are possible (I like Temple). (Need to tell you how to use debug menu to start a game)
5. Use Dpad-Up to toggle the camera mode to Fixed. Use Y + Dpad-Down to show actionstates and frame number (so you can see when the state has ended). Use the Cstick to tilt the camera a little bit, prioritising the feet to be flat.
6. Make sure all actionstates will have your character within the frame, and adjust the zoom with Dpad-Left + Cstick. You want the character highest point to always be below the actionstate text, so you can chop off the text later.
7. Once happy with a viewpoint, create a savestate with Dolphin and save it as a file to be safe.
8. Take screenshots of each action frame
  1. Actionstates where you need another character in frame are tricky. You need to press R + Dpad-Right with the character that you don't want in frame. This will turn their hitboxes on and make them invisible. (This method is not ideal and needs a better solution)
9. Organize each action in folders, per action state
10. Open folder as layers in GIMP, convert from image to paths using a GIMP script, export as SVG
11. Convert SVGs to Int16Arrays using a script