You can always find the latest release as part of the [ALttPNG Suite](https://github.com/fatmanspanda/ALttPNG/releases).

* v1.4
  * Update closer to `ZSPR` 1.0 specs
    * All Programs
      * Endianness of offset and length fields corrected
      * Writing custom glove upgrade colors not accidentally omitted
      * Fixed some misplaced variables
    * Just PNGto4BPP
      * Sprite metadata can now be edited, introducing fields for:
        * Sprite name (UTF-16)
        * Author's name (UTF-16)
        * Author's name (ASCII; 20 characters max)
      * Your name (both formats) can be saved as default for the application to load on-startup and on-demand
        * This will create a file called `myname.txt` in the same directory as your `PNGto4BPP.jar` file. Make sure to keep both files together.

* v1.3.5
  * Update toward new `ZSPR` format. This is version 2 of the `.spr` file format to allow further extensibility.
  * Spiffy uniform menu bars
  * **Note**: If you need to export to the previous format (for example, to still use apps that have not been updated to read the new `ZSPR` format), use [v1.3](https://github.com/fatmanspanda/ALttPNG/releases/tag/v1.3).

* v1.3
  * Look-and-feel changed from Nimbus to Metal
  * New app icon by Hoodyha
  * Fixed minor bug with export

* v1.1
  * Added YY-CHR-formatted palette reading
  * Added Paint.NET-formatted palette reading
  * Can patch ROMs directly with loaded `.spr` files

* v1.0
  * Initial release
