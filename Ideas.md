# Ideas
### Original reason why this script was started

This script started as a way to translate a long-standing VBScript to PowerShell. Below is a list of what the original script does

1. Connects to Active Directory and gets Current user information
1. Opens a Word Document Template in read-only mode
1. Replaces Template Placeholders with the stored user information
1. Copies edited template to Outlook's signature entries

### Scope

The scope of this script is to stay within 1-3 above. This script is originally for use by helpdesk admins to generate a word document for a specific user when their information changes(title, phone number, address, etc.) or when the original logon script fails.

I would like for the script to do at least the following.

1. Connect to Active Directory and get the specified user's information
1. Copy the word template as USERNAME-Signature.Docx (or something along those lines)
1. Open the new copy of the template.
1. Replace Template Placeholders with the stored user information

Any additional features other than the above are acceptable as long as the process above is completed. 

**Implementations in other scripting or programming languages acceptable.**