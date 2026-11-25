# Start and local programs

## Add a PRG or ZIP

Choose **Add PRG**, then **Browse**. The picker shows both `.prg` and `.zip` files. A direct PRG stays in its existing location. For a ZIP with one PRG, the launcher selects it automatically. For several PRGs, choose the startup file from the list of paths inside the archive. A ZIP needs at least one PRG. The launcher extracts the full archive with its directory structure and stores the imported files under its local program folder.

Set the entry name and choose **Save**. The launcher uses the selected PRG’s containing folder as the emulator’s working directory. Canceling the form or the startup picker discards that import.

## Run or edit an entry

- **Run PRG** or **Load PRG** uses the command shown in the preview. Double-click is a shortcut for the same operation.
- **Launch settings** edits the name, program path, and options for the selected entry.
- **Copy PowerShell** copies the command and its working-directory setup.
- **Duplicate entry** creates another entry for the same file so you can use different settings.
- **Remove from list** removes the entry and leaves the program files on disk.

The same actions are in the row’s right-click menu. **Use Start defaults** follows the settings saved on Start. Clearing it lets you save independent settings for the entry. Selecting a profile prefills those values.

## GIF recording

Use **GIF output** in launch settings for a saved recording path. **Save GIF** on Start temporarily overrides it for the launch. A blank override uses `demo.gif`. Relative GIF paths resolve against the PRG’s folder.
