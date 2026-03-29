# df-mod4-tools

This project demonstrates several digital forensics techniques including importing hash databases, creating notable hash sets, using hex editors to analyze file remnants, and simple encryption using CyberChef. These exercises help demonstrate how investigators identify, preserve, and recover digital evidence.

Exercise 1 — Import Hash Database

In this exercise, the NSRL hash database of known files was downloaded and imported into Autopsy. This allows investigators to automatically identify known system files and reduce noise during analysis. Using known hash databases helps investigators focus on suspicious or unknown files instead of common operating system files. A screenshot showing the imported hash database is included in the ex1 folder.

Exercise 2 — Create Hash Database of Evidence Files

In this exercise, the InChap09.dd file was loaded into Autopsy and files labeled "Special Project-A" were located and tagged as notable evidence. These tagged files were then used to create a new hash database of possible evidence files. This allows investigators to quickly identify these files across multiple systems. A screenshot showing the new notable hash database is included in the ex2 folder.

Exercise 3 — Hex Editor Match File Remnants

A Word document was created and hashed using ImHex. The SHA256 hash was then verified using PowerShell to confirm file integrity. The Jeffersonian Quotes document was opened in the hex editor and the first sector was selected and hashed. This demonstrates how investigators can identify file remnants even after deletion. A screenshot showing the calculated hash value for the first sector is included in the ex3 folder.

Exercise 4 — Simple Encryption

A simple message was created and saved as evidence.txt. The message was encrypted using CyberChef with Vigenère encoding and saved as nothing.txt. The encrypted message was then decoded using the same key and saved as recovered.txt. This demonstrates how simple encryption can hide evidence and how investigators can recover encoded data. A screenshot showing the encryption process is included in the ex4 folder.