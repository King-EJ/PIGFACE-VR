PIG FACE VR - v0.1.2
====================

<img width="1024" height="1536" alt="PIGFACE In VR_ Industrial Nightmare" src="https://github.com/user-attachments/assets/dcbb1220-71fb-493b-8d80-4bd7e7ee7452" />

Install
-
unzip to game folder, only tested with virtual desktop XR

**[Nefarius ViGEmBus](https://github.com/nefarius/ViGEmBus/releases) support - with the driver installed (ViGEmBusSetup_x64.msi in the zip) the VR
        controllers are a real virtual Xbox 360 controller ([Controls] InputMethod = Auto / ViGEm / InputSystem).**

VR controllers
-
  Left stick ............. walk (where you look)
  
  Right stick left/right = snap\smooth turn
  
  Right stick up / down .. D-pad UP (flashlight) / DOWN (drop weapon)
  
  Triggers = LT (sprint)/ RT (fire) 
  
  grips = LB (sprint)/ RB (aim)
  
  Y tapped = Y (swap weapons)    
  
  Y HELD 0.6 s = laser on / off (laser and dot)

  B tapped = interact\reload

  B hold = laser line toggle on / off (keep the dot)
  
  X + Y = Start
  
  left grip + Y = Back
  
  Stick clicks = LS (crouch)/ RS (kick)   
  
  Both stick clicks = re-centre
  
  Both stick hold 1.2 s = VR settings menu
  
  **Left grip + right stick click = ADJUST THE WEAPON (remembered per weapon)** "all weapons not adjusted yet"
  
  Left grip + left stick click  = ADJUST THE HANDS (X switches weapon / right hand / left hand)
    Hold the OTHER hand's trigger and move that hand - the weapon / hand moves with it. Sticks nudge.
    A = save, B = back to default.  (Saved in plugins\PigFaceVR\hand_offsets.txt)

  - Your head turns the player; the weapon sits on your right controller and shoots along its barrel (6DOF).
  - Interacting goes where the right controller points. The laser comes out of the gun barrel.
  - Sniper: aiming with a scoped weapon shows a small round scope view above the weapon.
  - Ammo floats left of the weapon, the health syringe icon right of your left hand.

Settings: BepInEx\config\pigface.vr.cfg (changes apply live) or the VR settings menu.

Issues
-
- when crafting right controller moves HUD view but left stick move cursor and A to select
- when using apartment laptop (jobs\store) walk all the way to it as close as you can press B and laser will appear you can click what you want map\store, when on map hold RT and move left stick to the area you want then close Laptop reopen laptop and laser will work correct again
- picking up weapon might put weapon in wrong location kick (R3) is easy way to put it in correct position
- some shadow issues
- in apartment hands look stretched
- 


Disable: to disable Mod rename winhttp.dll to winhttp.dll.bak

[VR Mod Manager](https://github.com/King-EJ/VR-Mod-Manager/releases/tag/VRModManager)

LICENSES
-
Uses Astien's OpenXR bridge. Free, non-commercial.

