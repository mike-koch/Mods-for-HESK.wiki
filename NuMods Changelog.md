**October 26 2014:** *Version 1.5.0*
 - **BUGFIX** #52: Some content has been contentified that was not in 1.4.1
 - **BUGFIX** #55: Email should not be a required field when editing the original message on the staff-end.
 - **BUGFIX** #56: The ticket table on the admin dashboard has been improved on mobile devices.
 - #53: Modified the column widths under the General NuMods settings tab to allow translations to fit more properly.
 - #54: Languages now support a `custom-text.php` file so language file updates won't overwrite custom text.
 - #59: Staff members can be disabled/enabled rather than deleting them entirely
 - #61: Admins can now indicate who can view the admin page, including other admins. Only admins with the "manage settings" permission can assign this permission to new/other users.
 - #62: Users can set the default setting for the "Don't send email notification to the customer" checkbox when replying to a ticket.
 - #64: IP addresses now link to a WHOIS lookup (via whois.domaintools.com)
 - #65: No one is able to edit the "God Admin" (ID = 1); the user with ID = 1 can edit their profile, but no one else.
 - #70: Notes now display below the green bar, keeping consistent with the default HESK layout.
 - #75: The delete link no longer appears for the currently logged in user

**September 28 2014:** *Version 1.4.1*
 - Fix to the upgrade SQL that was causing the upgrade to 1.4.0 to be impossible.

**September 28 2014:** *Version 1.4.0*
 - **BUGFIX:** #51: The "Forgot Tracking ID" dialog no longer shows up by default when viewing the view ticket page.
 - **BUGFIX:** #50: Deleting multiple statuses no longer causes an inconsistency on which statuses are deleted.
 - **BUGFIX:** #48: The print ticket page uses consistent styling for custom fields.
 - **BUGFIX:** #47: The panel layout on the admin dashboard is now corrected for when there are no tickets in the results table.
 - All NuMods settings can be managed on the settings page.
 - The ticket dashboard can automatically refresh based on the user's automatic refresh value on their profile.
 - The help desk can now be placed into maintenance mode (the back-end is still accessible in maintenance mode).
 - The e-mail requirement is no longer required for tickets created by a staff member.
 - IP addresses and email addresses can be banned, causing visitors using banned IPs/emails to not be able to submit tickets (*IP bans are not possible in POP3 fetching / e-mail piping*).
 - A ticket can now have "child" tickets (and can have a "parent").

**September 7 2014:** *Version 1.3.0*
 - Minor layout changes made to the staff homepage/dashboard
 - Ticket table columns can now be added / removed dynamically, allowing for showing of ticket owner and any enabled custom fields.
 - Additional updates to improve usability on mobile devices
 - The "Change language to" text only appears when multilanguage is enabled.
 - Minor UI changes to the "quick help" sections
 - Navigation menus now have the option to have icons displayed next to them. They can be displayed by changing the `$nuMods_settings['show_icons']` setting from `0` to `1` in `nuMods_settings.inc.php`.
 - ***EXPERIMENTAL:*** Right-to-left text support. This can be enabled by setting `$nuMods_settings['rtl']` to `1` in `nuMods_settings.inc.php`.  This feature is currently considered experimental, and any issues encountered should be reported via the GitHub issue tracker.

**August 5 2014:** *Version 1.2.4*
- HESK has been updated to version 2.5.5

**July 23 2014:** *Version 1.2.3*
- Issue #22 has been resolved. Users can now create a new ticket even when there are multiple pages of search results.

**July 13 2014:** *Version 1.2.2*
- Multilanguage support has been fixed. The language can be changed on the create/view ticket pages via the "Quick Help" section.

**June 30 2014:** *Version 1.2.1*
- Layout for viewing ticket replies on mobile devices has been fixed.
- The `viewport` meta tag has been re-added to the header.inc.php and headerAdmin.inc.php files.

**June 28 2014:** *Version 1.2.0*
- Staff members now have the ability to manage ticket statuses. You can now create, rename, change the color of the text, and delete statuses! Additionally, you can set multiple statuses as "closed"/resolved statuses, while specifying which status pertains to which action (such as "ticket closed by staff" vs. "ticket closed by customer").

**June 09 2014:** *Version 1.1.6*
- Ticket List and email suggestion dialog layout has been fixed on Firefox.
- Reference to non-existent variable has been fixed on the admin_ticket.php page (only visible when running in debug mode).

**June 07 2014:** *Version 1.1.5*
- The viewport meta tag has been added, allowing for mobile devices to leverage the mobile theme.
- Visual tooltips are now shown when hovering over an icon that does not have text associated with it (ex. the auto-assign lightning bolt).
- The NuMods theme colors can be modified via the nuMods_settings.inc.php file.

**May 21 2014:** *Version 1.1.3*
- Several strings have been contentified, allowing for translations.
- Page shown after client-side ticket submissions has been updated to look like the rest of NuMods.
- NuMods version number is now in a separate settings file and is visible on the Hesk settings page.

**May 17 2014:** *Version 1.1.2*
- The default HESK CSS Stylesheet is now properly loaded on all pages
- "Quick Help" has been renamed to "Saved Responses" on the Manage Canned Responses Page, since the tab is for saved responses
- The WYSIWYG editor now appears when editing/creating a KB article when WYSIWYG is enabled
- The NuMods version number now appears beneath the HESK version number on the Settings page
- The subject field for a KB article has been moved above the message box, instead of being on the left sidebar

**April 26 2014:** *Version 1.1.0*
- Small KB search is now usable
- Ability to add additional navigation elements to the client-side navigation bar
- Ability to add additional navigation elements to the admin/staff-side navigation bar
- Ability to add additional "blocks" to the help desk homepage

**March 26 2014:** *Version 1.0.3*
- Button alignment has been fixed for some buttons that span multiple lines with other buttons that do not.

**March 24 2014:** *Version 1.0.2* 
- Index page button text can now span 3 lines instead of 1

**March 21 2014:** *Version 1.0.0*
- Initial Release