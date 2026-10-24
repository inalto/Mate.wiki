# Sharing

You can give a book to someone else, or to another device, with tools you already use. Mate runs no server and has no account. It either saves a `.mate` file into a folder your sync app watches, or uploads it to your own Nextcloud and gives you a link.

A shared book is a `.mate` archive: the whole book with its pages, ink, images and PDFs. See [[Data Model]] for the format.

## The Share dialog

Open the menu on a book card in the Library and choose **Share…**. The dialog has two parts.

1. **Save a copy to a synced folder.** One button per synced folder Mate found, plus **Choose another folder…**.
2. **Nextcloud.** Upload the book and get a link.

The export dialog, with Mate archive selected, also points you here: "To send this book to someone, use Share… from the book menu."

## Save a copy to a synced folder

Mate looks for the folders that cloud apps keep in sync on this computer. It reads only their local configuration. It does not talk to any cloud service, and it does not need your account.

| Service | Where Mate looks |
|---|---|
| Dropbox | `info.json` in `%APPDATA%\Dropbox`, `%LOCALAPPDATA%\Dropbox` or `~/.dropbox`. Personal and business folders. |
| Google Drive | Windows: a drive whose volume label is "Google Drive" (its `My Drive` folder if there is one). macOS: `~/Library/CloudStorage/GoogleDrive-<account>`. |
| OneDrive | Windows: the `OneDrive`, `OneDriveConsumer` and `OneDriveCommercial` environment variables. macOS: `~/Library/CloudStorage/OneDrive-*`. Work and school folders show the organisation name. |
| iCloud Drive | macOS: `~/Library/Mobile Documents/com~apple~CloudDocs`. Windows: `%USERPROFILE%\iCloudDrive`. |
| Nextcloud desktop | The folders listed in `nextcloud.cfg` in `%APPDATA%\Nextcloud`, `$XDG_CONFIG_HOME/Nextcloud`, `~/Library/Preferences/Nextcloud` or `~/.config/Nextcloud`. |

A folder that is listed but missing on disk is dropped. If nothing is found the dialog says "No synced folders found on this computer." Use **Choose another folder…** to pick any folder.

Press a folder button and Mate writes:

```
<Folder>/Mate/<Book title>.mate
```

- The `Mate` subfolder is created if needed.
- Characters that Windows, macOS or Nextcloud reject (`\ / : * ? " < > |` and control characters) are removed from the title. Names are trimmed and cut at 120 characters. An empty title becomes `Book`.
- If the name is taken, Mate adds a number: `Maths term 1 (2).mate`. It never overwrites an earlier copy.
- The file is written to a temporary name and renamed, so a failure leaves no half-written file.

The dialog then shows the path and **Show in folder**. Your sync app uploads the file. To send it to someone, create the share link in that app (for example "Copy Dropbox link"), the way you would for any file.

## Nextcloud: upload and get a link

### Sign in (once)

1. Open **Settings → System → Sharing**.
2. Type your server address, for example `cloud.example.com`, and press **Sign in**. Mate adds `https://` if you leave it out and drops anything from `/index.php` on. Plain `http://` is accepted only for `localhost`.
3. Your browser opens the Nextcloud sign-in page (Login Flow v2). Approve Mate there.
4. Mate waits ("Waiting for you to approve in your browser…") and checks every 2 seconds. **Cancel** stops it.
5. When you approve, Nextcloud hands Mate an **app password**, a password made only for this app.

What is stored and where:

| Item | Where |
|---|---|
| Server, user name and app password | The OS keychain, account `nextcloud` (one entry: `server`, `user`, `app password`) |
| Your real Nextcloud password | Never seen by Mate |
| The sign-in poll token | Kept in memory in the Rust side only, until sign-in finishes |
| `settings.json` | Nothing about Nextcloud |

The interface only learns the server and the user name ("Signed in as ann on https://cloud.example.com"). The app password never leaves Rust.

**Sign out** asks the server to revoke the app password (best effort) and removes it from the keychain either way. You can also revoke it in Nextcloud under Security.

### Upload and share

1. **Share…** on a book. The Nextcloud part shows "Signed in as … on …".
2. Choose **Link expires**: Never, After 7 days or After 30 days.
3. Press **Upload and get link**.
4. Copy the link with **Copy**.

Mate does this:

1. Creates the folder `Mate` in your Nextcloud files if it is missing.
2. Uploads the book as `/Mate/<Book title>.mate` (WebDAV). A file with the same name is replaced.
3. Creates a public link (OCS share, read only) with the expiry date you chose.

If that file already had a public link, Mate keeps the same link and updates its expiry. Anyone who has the link can download the file until it expires or you delete the share in Nextcloud. Uploads allow extra time for big books (30 seconds plus about one second per 256 KiB).

If you are not signed in, the dialog says to set it up in Settings → Sharing.

## Receiving a `.mate` file

`.mate` is a registered file type ("Mate archive").

- **Double-click** a `.mate` file, or choose **Open with → Mate**. Mate opens its import flow and adds the book to your library.
- Or use **Import notes…**, or drag the file onto the window. The import dialog accepts `.mate`.
- The book arrives as a new, unshelved book at the end of the library. Mate gives every page new ids, so importing the same file twice makes two copies. Archives from a newer Mate version are refused.

On Linux the file type is declared in the package (`application/x-mate-archive`). Registration was not verified on a Linux desktop. If double-click does nothing there, use the import dialog.

See [[Importing]] for the import dialog, and for the formats from other apps.

## Not supported yet

| Not supported | Why |
|---|---|
| Google Drive, Dropbox and OneDrive APIs (upload and link from inside Mate) | Each needs an OAuth client that the project registers and owns, with its own review and terms. The folder route works today without any of that. Listed in the [[Roadmap]]. |
| OS share sheets (Windows Share, macOS Share menu) | They are per-platform native code and are not part of this release. |
| Deep links (`mate://` links that open a book) | Not built. |
| Live co-editing or sync between devices | Out of scope. A `.mate` file is a copy. |

## Privacy

- Saving into a synced folder sends nothing from Mate. The sync app you chose does the uploading.
- Nextcloud: the book is sent to the server you signed in to, only when you press **Upload and get link**. Nothing is sent in the background.
- The share link is created by your server. Mate does not see who opens it.
