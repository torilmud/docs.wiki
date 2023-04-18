<!-- markdownlint-disable MD033 -->
# Colors on TorilMUD

## Basic ANSI Colors (16 Colors)

To add **color** to text, using the following codes will colorize all the text that follows:
| Color Name| Normal Code | Bold Code |
| :-------- | :---------- | :-------- |
| White     | &cw         | &cW       |
| Red       | &cr         | &cR       |
| Yellow    | &cy         | &cY       |
| Green     | &cg         | &cG       |
| Cyan      | &cc         | &cC       |
| Blue      | &cb         | &cB       |
| Magenta   | &cm         | &cM       |
| Black     | &cl         | &cL       |
| Normalize | &N          | &N        |

* **Capitalization:** Notice the capital versions of letters are for bold colors and lowercase versions of for regular, or dark, colors.

* **Normalize:** This means the default color, which is usually white but may be different depending on the player's client. The main function of this is you should always end lines with `&N` so that your ANSI wont bleed into the game text that follows.

* **Dull Black:** `&cl` will blend into the MUD's background so it should not be used.

* **Blinking Text:** Replacing the initial `c` in the ansi code with `=L` will make it blinking text. (Example: &=Lr Will make blinking dull red) _**This is not normally used!**_

## Extended ANSI Colors (256 Colors)

* Use the following syntax: `&f000`, `&b000`, and `&u000`, Where 000 is the three-digit code found on the table below:

<img align="left" src="https://user-images.githubusercontent.com/915401/179429539-b2cdddb5-e2a1-4b49-8e93-866e8ff404ac.jpg"></img>
<br clear="left"/>

* The `&b000` and `&f000` formats are for background and foreground coloring. If you use them both together, be sure the `&b000` is before the `&f000`. The `&u000` format is for underline. It does not work on most clients, so isn't recommended to be used.

### Extended ANSI Defaults

* Not all MUD Clients currently support 256 colors unfortunately, below is a chart of the base color that a player will see instead of the 256 color you may have used.

<img align="left" src="https://user-images.githubusercontent.com/915401/179429533-52e9db5a-5d0c-4de1-ad42-fd0086d14728.jpg"></img>
<br clear="left"/>

## Race ANSI Reference

* The following are the colors used for the player races.

| Races |
| :--- |
| &f027Human |
| &f069Barbarian |
| &f056Drow Elf |
| &f117Moon Elf |
| &f226Shield Dwarf |
| &f001Duergar |
| &f094Halfling |
| &+RGnome |
| &f066Ogre |
| &f112Troll |
| &f040Half&f244-&f040Elf |
| &f198Illithid |
| &f237Yuan&f232-&f237Ti |
| &f235Lich |
| &+gMyconid |
| &f070Orc |
| &f028Half&f234-&f028Orc |
