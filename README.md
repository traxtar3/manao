# Manaʻo

A second brain in a single web page: quick notes and to-dos, kept in a file you own.

*Manaʻo* is Hawaiian for thought or idea.

There is nothing to install, no server and no account. The page makes no internet connections. Put it in a folder, including one that syncs such as OneDrive, and open it.

## What it does

- Notes and to-dos, with tags, pins, due dates and search; mark a card Thought (purple) or Long game (gray)
- Quick add that understands what you type: `Send the report Friday #staff` becomes a to-do due Friday, tagged staff
- Documents attached to cards, up to 25 MB each
- Three themes: dark, light and ASCII, which is modeled on 1990s text-mode dashboards
- Permanent deletion: there is no archive, and a card's documents are deleted with it

## Setup

You need Chrome or Edge on a computer. Firefox and Safari can't save to local files.

1. Download `second-brain.html` and put it in a folder of its own.
2. Open it from that folder and click **Connect folder**. Choose the same folder.
3. Agree to create a new data file.

The next time you open the page, your cards load by themselves. The browser may ask you to click **Click to reconnect** before it lets the page save again. On another computer, connect the folder once there too.

If your browser or workplace blocks access to whole folders, use **Data file only**. Everything except documents still works.

## Where things are kept

| File | Contents |
|---|---|
| `second-brain.html` | The page |
| `second-brain-data.json` | Your cards. Created for you; keep this name so the page can find it |
| `attachments/` | Copies of the documents you attach. Your originals are never changed |

## Good to know

- **Not encrypted.** Anyone who can open the folder can read your cards and documents. Keep it somewhere suited to what you put in it.
- **Deleted means deleted from the page.** A syncing service may still hold old versions or a recycle bin.
- **Built for one person.** Each save starts from the latest file, and the page won't overwrite a card that changed elsewhere. Let the folder finish syncing before you switch computers.
- **Use a data file you trust.** The page loads it as a script so that it can open by itself, so don't use one from someone you don't know.

## Contributing

`.gitignore` blocks everything except the files listed in it, so your own cards and documents can't be committed by accident.

## License

[MIT](LICENSE)
