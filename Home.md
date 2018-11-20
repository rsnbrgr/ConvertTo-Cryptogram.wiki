# ConvertTo-Cryptogram
This PowerShell script creates a fun "cryptogram" from any quote, phrase, or line of text you specify.  It converts a phrase to a "cryptogram" for people who like puzzles.  You solve the cryptogram by substituting a letter for each letter presented.  No letter represents more than one corresponding letter, and no letter represents itself.

See Twitter's [@BibleCryptogram](https://twitter.com/BibleCryptogram) account for a working example of how you can use this program.

## Three common ways to call this script
1. `ConvertTo-Cryptogram`

The script will ask you to enter a phrase and then convert it to a cryptogram with the details you need for its solution set.

2. `ConvertTo-Cryptogram [-Phrase] <string> [<Common Parameters>]`

For example, the string `"I think, therefore I am"` will convert to a cryptogram with the details you need for its solution set.

3. `Get-Content quotes.txt | % { (ConvertTo-Cryptogram $_).Encoded }`

This will convert each line in a text file to a cryptogram, each with a different solution set.