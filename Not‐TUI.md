Despite the fact it seems like Eldoria is leveraging a TUI to create all the "windows" that appear in the buffer, its not. Everything in each buffer is a large conglomeration of ANSI cursor positioning calls followed by, optionally, further ANSI SGRs and, minimally, text to display in the buffer at a given Buffer Cell. All this is facilitated by the ATString construct. The "contents" of a given "window" are not relative to the position/geometry/confines of the "window". This was a conscious design choice as no suitable TUI library existed for PowerShell and, as of now, likely doesn't. However promising it may seem, I don't consider libraries like [Spectre.Console](https://spectreconsole.net/) a viable option, not least of which because it's not PowerShell native. That said, I've no intention of "shoring up" whatever code exists here in Eldoria to extrapolate into a TUI library for PowerShell. Maybe that could be left to some other poor soul.

## Example

The simplest demonstration of these concepts can be found in the StatusWindow class. It may not be useful to examine the base class WindowBase since it doesn't really illustrate patterns and techniques used to draw "window content" to the buffer; it's only concerned with the geometry and border handling.

## Drawing Techniques

There are some primitive drawing techniques employed here to make buffer updates minimal as well as fast, and some that are simply required.

To start, the required techniques mostly revolve around the use of blanks. There's no real way for the buffer to maintain whether specific cells are dirty or not, and if one were to overwrite existing content in cells, this usually would be okay except for when the overwrite text is shorter than what was originally in the target cells; this can cause "graphical" issues. To alleviate this, any portion of a row where text is to be written has a blank associated with it that's equal in length to the maximum width of the specific field. When a drawing flag is marked as dirty and a redraw occurs, the blank is drawn first followed by the text that's supposed to be updated. This concept forms the foundation for virtually all seemingly complex displays (menus, paged inventories, etc.).

Drawing Flags are another crucial technique. Drawing Flags are simply that: flags that dictate whether a specific portion of a window, be it a border or content, are drawn. Within the context of Eldoria they're likely not implemented in the most effective or efficient way, but it works. Given the common nature of this, the fact that I didn't extract the code and make a class of it seems almost criminal.

## ANSI Escape Sequences and the ATString Composition

The core of what makes Eldoria possible is the pervasive and strategic use of ANSI Escape Sequences, specifically Select Graphic Renditions (SGRs). A scant few Control Sequence Introducers (CSIs) are used, but their use is rare. Eldoria relies on a variety of SGRs, some of which require modern terminal emulators that support the following functionality:

* 24-bit color
* Blink (slow only)
* Italic
* Underline
* Video Invert
* Double Underline

Eldoria doesn't attempt to determine the capabilities of the current terminal emulator, and given the inherent complexity with trying to do so, I don't really care to. Use Windows Terminal. It's modern, it's feature-rich, it works. There's no reason not to use it nowadays.

Each of these capabilities is expressed in escape sequences that are codified in a _namespace_ class called ATControlSequences. This may or may not make sense given the prolific use of global variables, but whatever. Several abstractions are provided to be able to use these ANSI Escape Sequences in an object-oriented fashion, such that reading the code in higher-order constructs makes sense syntactically. For example, classes like ATForegroundColor24 may seem superfluous when considered in isolation, but when it's used in WindowBase abstractions for example, it makes a lot more sense by just reading it. Each of these base constructs has a "*None" variant that introduces, perhaps, a bit of e-waste, but offers an obviated expression of an empty String; the usefulness of this can also not be understated. The base constructs are as follows:

* ConsoleColor24; Forms the basis of expressing 24-bit colors.
* ATForegroundColor24; Forms the basis for actually using a 24-bit color with an ANSI 24-bit foreground color escape sequence.
* ATBackgroundColor24; Forms the basis for actually using a 24-bit color with an ANSI 24-bit background color escape sequence.
* ATDecoration; Forms the basis for using several text modifiers including Blink, Italic, Underline, and Strikethru.
* ATCoordinates; Forms the basis for expressing a coordinate pair in the "screen buffer system". This is always inverted compared to Cartesian coordinate pairs which can cause confusion for people. It's always ordered as Y, X - or row, column - rather than X, Y.

A convenience composition of these constructs emerges in the form of ATStringPrefix. It consolidates ATForegroundColor24, ATBackgroundColor24, ATDecoration, and ATCoordinates. And, finally, we arrive at ATString. ATString is a composition of an ATStringPrefix, a basic String, and a Boolean to indicate whether the resultant String formation is appended with an ANSI Formatting Reset sequence. The power and flexibility this provides is immense.

However powerful ATString is itself, its usefulness is limited to entire lines of text, which may not be problematic itself, but if you wish to compose single lines of text that feature independent formatting on a word-by-word basis, ATString itself isn't enough. This is where ATStringComposite comes in. This class is a lightweight wrapper for what's effectively little more than a Linked List of ATString instances. The key to this working is that in the ToAnsiControlSequenceString implementation, each instance of ATString in the Linked List is appended to a String through their own ToAnsiControlSequenceString calls, and the resultant String is returned to the caller. This ensures that the calling interfaces aren't foreign and you still get the String you expect with the high degree of custom formatting. ATStringComposite sees extensive use in more complex constructs like certain WindowBase specializations.

## "Images"

