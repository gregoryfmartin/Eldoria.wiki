Welcome to the wiki for the as-of-now unnamed PowerShell Console Adventure Game (I now call this Eldoria, but it's whatever)! This wiki contains all sorts of information relative to the program including details for both players and programmers. The code is well documented so following along with it should be easy if you're interested in reading the source.

# System Requirements

Although this is a PowerShell game, there are still some requirements!

* PowerShell Core 7.3.0 or greater (.NET 6.0 or greater)
* Windows Terminal (1.21.X or greater)

This should be a no-brainer, but Eldoria has been tested successfully on the following versions of Windows, both x64 and ARM (where applicable):

* Windows 10 Home
* Windows 10 Professional
* Windows 10 Enterprise (IoT)
* Windows 11 Home
* Windows 11 Professional
* Windows Server 2019/2022/2025

# Playing Experience

Because there are a lot of factors that can be considered with modern terminal programs, especially those of theming, and for a variety of other reasons, it's not ideal to enforce a strict terminal styling. The following settings are what this program has been tested under and are in the opinion of the author the recommended settings. Of course, there's nothing enforcing any of these, so feel free to do as you please!

With the addition of emoji, the font used to play the game with matters. Use of emoji is restricted to simple characters due to an inability to reliably determine if a particular font supports complex characters (i.e. those that require multiple code points combined with zero width joiners). More information on _some_ tested fonts will be included below. Note that this list isn't comprehensive due strictly to the sheer number of available fonts. Note also that the enablement of ligatures can cause unexpected rendering effects. Eldoria wasn't developed with ligatures in mind, so you may want to disable them or switch to a monospaced font that doesn't have them.

## Windows

* Windows Terminal using the PowerShell terminal (NOT Windows PowerShell)
* Color Scheme should be set to Tango Dark
* Font should be set to Cascadia Code
* Font Size should be set to 12
* Cursor Shape should be set to Bar (|)
* Transparency is optional, but if used, it should be set to 80%. Acrylic Material can be used as well.

## Linux

### CAVEAT
Current versions of the code use functionality that isn't implemented in .NET Core on Linux, which is unfortunately crucial to the gameplay experience. Hence, Linux compatibility is broken at this time. ETA for this is unknown.

## MacOS

### CAVEAT
Current versions of the code use functionality that isn't implemented in .NET Core on Mac, which is unfortunately crucial to the gameplay experience. Hence, Mac compatibility is broken at this time. ETA for this is unknown.

# Starting the Game

**NOTE: Because this program is still in development, the following process is relative to testing. This process will likely mirror a production release, but the information here is for testing purposes only.**

1. Clone this repository to a local directory of your choice.
2. Change directory to the repository location.
3. Ensure that your Execution Policy is set to either Bypass or Unrestricted (the script is unsigned at this time).
4. Execute the EldoriaAlpha.ps1 file.