Despite the fact it seems like Eldoria is leveraging a TUI to create all the "windows" that appear in the buffer, they're not. Everything in each buffer is a large conglomeration of ANSI cursor positioning calls followed by, optionally, further ANSI SGRs and, minimally, text to display in the buffer at a given Buffer Cell. All this is facilitated by the ATString construct. The "contents" of a given "window" are not relative to the position/geometry/confines of the "window". This was a conscious design choice as no suitable TUI library existed for PowerShell and, as of now, likely doesn't. However promising it may seem, I don't consider libraries like [Spectre.Console](https://spectreconsole.net/) a viable option, not least of which because it's not PowerShell native. That said, I've no intention of "shoring up" whatever code exists here in Eldoria to extrapolate into a TUI library for PowerShell. Maybe that could be left to some other poor soul.

## Example

The simplest demonstration of these concepts can be found in the StatusWindow class. It may not be useful to examine the base class WindowBase since it doesn't really illustrate patterns and techniques used to draw "window content" to the buffer; it's only concerned with the geometry and border handling.

## Drawing Techniques

There are some primitive drawing techniques employed here to make buffer updates minimal as well as fast, and some that are simply required.

To start, the required techniques mostly revolve around the use of blanks. There's no real way for the buffer to maintain whether specific cells are dirty or not, and if one were to overwrite existing content in cells, this usually would be okay except for when the overwrite text is shorter than what was originally in the target cells; this can cause "graphical" issues. To alleviate this, any portion of a row where text is to be written has a blank associated with it that's equal in length to the maximum width of the specific field. When a drawing flag is marked as dirty and a redraw occurs, the blank is drawn first followed by the text that's supposed to be updated.

Drawing Flags are another crucial technique. If Drawing Flags were not employeed, the buffer will either scroll content inadvertently or 