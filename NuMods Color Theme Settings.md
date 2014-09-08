New in version v1.1.5 is the ability to easily modify the colors of the NuHesk theme.  All colors are defined in the `nuMods_settings.inc.php` file.  Below is the representation of each color "name" to its respective location in NuHesk:

 - `navbarBackgroundColor`: The main color of the top navigation bar. This applies to both the client and staff-side.  It defaults to `#414a5c` (dark blue).
 - `navbarBrandColor`: The text color of the "brand" on the left (also the name of the Help Desk). It defaults to `#d4dee7` (a gray color).
 - `navbarBrandHoverColor`: The text color of the "brand" on the left when the use moves their mouse over the text. It defaults to `#ffffff` (white).
 - `navbarItemTextColor`: The text color of the navigation items on the navigation bar (by default "Home", "Ticket", and "Knowledgebase" are the three items on the client-side). It defaults to `#d4dee7` (a gray color).
 - `navbarItemTextHoverColor`: The text color of the navigation items on the navigation bar when the user hovers over one of the items. It defaults to `#ffffff` (white).
 - `navbarItemTextSelectedColor`: The text color of the navigation items on the navigation bar when the user clicks on an item, and a dropdown menu appears (such as "Ticket"). It defaults to `#ffffff` (white).
 - `navbarItemSelectedBackgroundColor`: The background color of the navigation items on the navigation bar when the user clicks on an item, and a dropdown menu appears (such as "Ticket"). It defaults to `#2d3646` (dark blue; darker than the default navigation background color).
 - `dropdownItemTextColor`: The text color of a dropdown item. It defaults to `#333333` (near-black).
 - `dropdownItemTextHoverColor`: The text color of a dropdown item when the mouse hovers over it. It defaults to `#262626` (near-black).
 - `dropdownItemTextHoverBackgroundColor`: The background color of a dropdown item when the mouse hovers over it. It defaults to `#f5f5f5` (near-white). The gradient effect is handled by Bootstrap.
 - `questionMarkColor`: The text color for the question mark circle, as seen on the "Settings" page and on other various pages. It defaults to `#000000` (black).

*Any other colors are Bootstrap defaults, and were not created / modified in NuMods.*