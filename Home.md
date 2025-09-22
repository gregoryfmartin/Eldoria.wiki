Welcome to the wiki for the as-of-now unnamed PowerShell Console Adventure Game (I now call this Eldoria, but it's whatever)! This wiki contains all sorts of information relative to the program including details for both players and programmers. The code is well documented so following along with it should be easy if you're interested in reading the source.

# System Requirements

Although this is a PowerShell game, there are still some requirements! The information here has been copied from the README. Recently, cross-platform compatibility has been restored and is under active development.

## Operating System

* Windows 10 (AMD64/ARM64) or greater
* Windows Server 2019 or greater
* MacOS (latest version)
* Linux

## PowerShell

* PowerShell Core 7.3.0 or greater

## Terminal Emulators

### Windows

* Windows Terminal 1.21.x or greater

### MacOS

* iTerm2 (latest version)

### Linux

* Alacritty
* Kitty
* GNOME Terminal

## Caveats

### MacOS

* Your Mac needs to have the latest version of the .NET Framework installed. A complete guide to installing it can be found here: https://learn.microsoft.com/en-us/dotnet/core/install/macos. For Mac testing, .NET has been installed via brew.
* Your Mac needs to have the latest version of PowerShell installed. A complete guide to installing it can be found here: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-macos?view=powershell-7.5. For Mac testing, PowerShell has been installed manually by downloading the binary from the official GitHub repository's Releases.
* iTerm2 doesn't support DEC Blink SGRs, so text that blinks as a consequence of this sequence will not work. This is not a detriment to the game play experience. Currently, no workaround has been devised.

### Linux

* Your Linux distribution needs to support the latest version of the .NET Framework. A complete guide to installing the .NET Framework on Linux is found here: https://learn.microsoft.com/en-us/dotnet/core/install/linux. Eldoria has been tested on the __dotnet-8*__ and __dotnet-9*__ packages on the following distributions:

  * Red Hat Enterprise Linux 8.x or greater
  * Oracle Enterprise Linux 8.x or greater
  * Rocky Linux 8.x or greater
  * Alma Linux 8.x or greater

* Your Linux distribution needs to support PowerShell Core 7.3.0 or greater. A complete guide to installing PowerShell on Linux is found here: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-linux?view=powershell-7.5. Eldoria has been tested against PowerShell Core 7.3.0 or greater on the aforementioned Linux distributions.
* Alacritty and Kitty don't support DEC Blink SGRs, so text that blinks as a consequence of this sequence will not work. This is not a detriment to the game play experience. Currently, no workaround has been devised.

# Playing Experience

Because there are a lot of factors that can be considered with modern terminal programs, especially those of theming, and for a variety of other reasons, it's not ideal to enforce a strict terminal styling. The following settings are what this program has been tested under and are in the opinion of the author the recommended settings. Of course, there's nothing enforcing any of these, so feel free to do as you please!

With the addition of emoji, the font used to play the game with matters. Use of emoji is restricted to simple characters due to an inability to reliably determine if a particular font supports complex characters (i.e. those that require multiple code points combined with zero width joiners). More information on _some_ tested fonts will be included below. Note that this list isn't comprehensive due strictly to the sheer number of available fonts. Note also that the enablement of ligatures can cause unexpected rendering effects. Eldoria wasn't developed with ligatures in mind, so you may want to disable them or switch to a monospaced font that doesn't have them.

## Windows

* Windows Terminal
* Color Scheme should be set to Tango Dark
* Font should be set to Cascadia Code
* Font Size should be set to 12
* Cursor Shape should be set to Bar (|)
* Transparency is optional, but if used, it should be set to 80%. Acrylic Material can be used as well.

## Linux

GNOME Terminal, Kitty, and Alacritty should work fine.

## MacOS

iTerm2 works best.

# Starting the Game

**NOTE: Because this program is still in development, the following process is relative to testing. This process will likely mirror a production release, but the information here is for testing purposes only.**

Eldoria has migrated to a PowerShell Module layout. This has changed how the game is setup/invoked. When the game is complete, it'll hopefully be uploaded to PSGallery barring content restrictions. Until then, you can perform the following steps to download/bootstrap/run the game:

* Download this repository in its entirety or clone the master branch into a local directory on your computer.
* Open your terminal emulator, start PowerShell if it's not your default shell, and navigate to the directory where the repository is located at.
* Ensure that your terminal window is AT LEAST 90 columns by 40 rows in size.
* Import the module: `Import-Module .\Eldoria.psm1 -Force`. This will bootstrap the game (could take a minute or two).
* Once the bootstrap is complete, you'll be told that you can start the game by running the cmdlet `Start-Eldoria`. Run this to start the game.