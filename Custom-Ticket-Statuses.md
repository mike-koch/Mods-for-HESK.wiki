Custom ticket statuses allow the help desk to use more statuses than the default statuses.

### Creating / Editing / Deleting Statuses
Custom statuses can be modified by going to Tools -> Statuses. A table containing each status will appear with the following properties:

| Property | Description |
|----------|-------------|
| Name | The name of the status, translated |
| Language Key | The language key for the status (i.e. if your language key is "pending", you should have a line containing `$hesklang['pending']` in `text.php` or `custom-text.php`) |
| Text Color | This is the hex color code for the status that will be used on the ticket search page and export search page |
| Closable? | _**This setting is ignored if the "Closed?" checkbox is checked for this status**_. <br><br>Determines if the customer staff is able to close a ticket in this status.<br><br>**Yes:** Both customers and staff can close a ticket in this status.<br>**Customers only:** Customers can close a ticket in this status, but staff cannot.<br>**Staff only:** Staff can close a ticket in this status, but customers cannot.<br>**No:** No one is allowed to close a ticket in this status. |
| Closed? | If checked, tickets will be considered closed if they are set to this status. |
| Delete | If checked, the status will be deleted after clicking "Save". Items with a "no"/"ban" icon indicate that the status cannot be deleted |

### Setting a Default Status for a Particular Action
When various actions are performed in the help desk, the status of the ticket can change. These options define what status the ticket is set to when the action is performed.

| Action | Allowed Statuses |
|--------|-------------|
| A new ticket is created | Non-closable statuses |
| Customer clicks the "Close ticket" link | Statuses that can be closed by client only, or both |
| Customer replies to ticket | Non-closable statuses |
| Staff clicks the "Close ticket" link | Statuses that can be closed by staff only, or both |
| Staff clicks the "Open ticket" link | Non-closable statuses |
| Staff replies to ticket | Non-closable statuses |
| Ticket is locked | All statuses |
| Ticket is auto-closed | Closable statuses |