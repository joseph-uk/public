# How to publish a document

You need: Node.js with `npx`, `git`, and the readable HTML file you want to publish. The readable file is never committed to this repository.

## 1. Choose a password

Follow the advice in `ENCRYPTION.md` (four or more random words). Put it in an environment variable for the current terminal only, so it does not end up in shell history or in a file:

```bash
read -rs -p "Password: " STATICRYPT_PASSWORD && export STATICRYPT_PASSWORD
```

StatiCrypt reads the password from `STATICRYPT_PASSWORD` by itself, so it never appears on the command line (where other users of the computer could see it).

## 2. Encrypt the document

From the root of this repository, replace `SOURCE.html` with the path of the readable file and `NAME` with a short lowercase folder name (letters, digits and hyphens):

```bash
npx --yes staticrypt@3.5.4 SOURCE.html \
  --config false \
  --directory reports/NAME \
  --template-title "Protected document" \
  --template-instructions "Enter the password you were given to read this document." \
  --remember false
mv reports/NAME/SOURCE.html reports/NAME/index.html
```

Result: `reports/NAME/index.html`, containing only the encrypted version. If the source file has a different name, change the `mv` line to match.

- `--config false` stops StatiCrypt writing a `.staticrypt.json` file, so no extra file needs committing.
- `--remember false` removes the "Remember me" box, so the browser does not keep the password between visits. Remove that option if you prefer convenience.
- Do not add `--short`. That option hides the warning about short passwords, and the warning is useful.

## 3. Check it locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/reports/NAME/`, enter the password and confirm the document appears. Stop the server with Ctrl+C. Also confirm that a wrong password is refused.

## 4. Do not list it

Documents are not listed in `README.md` or anywhere else in this repository, and the front page is blank. Give `NAME` an unguessable suffix (for example `notes-8f3a2c`) so that only people given the link can find it. Keep your own private list of which folder holds which document.

## 5. Commit and push

```bash
git add reports/NAME
git commit -m "Add NAME (encrypted)"
git push
```

GitHub Pages rebuilds in about a minute. The document is then at `https://joseph-uk.github.io/public/reports/NAME/`.

## 6. Share

Send the link and the password in **separate** messages.

## Updating a document

Repeat steps 2 to 5 with the same folder name and the same (or a new) password. Old versions stay readable in git history, so if a version contained something that must not be public, treat that as a leak: do not rely on deleting it.

## Removing a document

```bash
git rm -r reports/NAME
git commit -m "Remove NAME"
git push
```

Removing a document removes it from the live site only. Anyone who already has the file keeps it, and the history keeps it too.

## Checklist before every push

- [ ] I am publishing the **encrypted** file, not the readable original.
- [ ] The password is not written in any file, commit message or the README.
- [ ] The document contains no secrets (see `ENCRYPTION.md`).
- [ ] The folder name reveals nothing sensitive and the document is not listed anywhere.
- [ ] If the password is shorter than 14 characters, the owner has knowingly accepted that (StatiCrypt asks for confirmation; `--short` skips the question).
