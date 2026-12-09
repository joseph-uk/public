# How the lock works

## In one paragraph

Each document is a single HTML file that has been encrypted with an off-the-shelf tool called [StatiCrypt](https://github.com/robinmoisson/staticrypt). The published file contains a password box and the encrypted document. When a visitor types the right password, their web browser decrypts the document on their own computer and shows it. The password is never sent anywhere, and this site has no server.

## What the tool does

- StatiCrypt turns the document into encrypted text using AES-256 (an industry-standard cipher).
- StatiCrypt turns the password into the encryption key using PBKDF2, a deliberately slow method that makes each password guess expensive.
- The browser's built-in WebCrypto feature does the decryption. No extra library is downloaded by the visitor for this.

## What the lock is good for

- Keeping search engines, link-preview bots and casual passers-by out.
- Sharing a document with family or friends by sending the link and the password separately.

## What the lock is NOT good for

- **Not for secrets.** This repository is public. Anyone can download the encrypted file and try passwords offline with no limit on the number of guesses. A long random passphrase makes that impractical today, but a short or guessable password does not.
- **Not for password storage, credentials, keys, identity documents or financial account details.** Never publish these here, encrypted or not.
- **Not revocable.** Once someone has the encrypted file and the password, changing the password later does not remove their copy of the old file. Old versions also stay in the git history.
- **Not proof of who is reading.** Everyone shares the one password.
- The document title in `README.md` and the folder name are visible to everyone.

## Choosing a password

- Use at least four random words (for example from a dice-based word list), or 20 or more random characters.
- Never reuse a password from anywhere else.
- Do not commit the password to this repository, put it in a file, or send it in the same message as the link.
- Make one password per document, or per audience, so that sharing one document does not open others.

## Standard settings

All documents are encrypted with the same command and defaults so that the approach is repeatable. See `PUBLISHING.md`. StatiCrypt version at the time of writing: 3.5.4.
