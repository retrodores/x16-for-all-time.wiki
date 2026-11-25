# Emulators and profiles

## Manage X16Emu builds

Use **Install or update** to install official X16Emu Windows releases into separate version folders. You can also use **Register existing** to select an unpacked folder or an executable. **Edit emulator** changes the display name or executable, and lets you select whether the build supports standard X16Emu options.

**Overwrite existing installation** replaces the selected emulator folder. If replacement or registration fails, the launcher attempts to restore the original folder. **Remove from list** removes the registration. The confirmation also offers a separate option to delete the directory and its contents. Programs tied to a removed build keep their options and can be reassigned.

## Configure profiles

Each emulator has a **Default** profile. From the profile list you can add, edit, duplicate, delete, or choose another profile as the default. Prefilling a program or Start defaults from a profile copies the values into that configuration. Later changes to the profile apply when you select it again.

- **CPU** offers emulator default, **65C02**, and **65C816**. Select a CPU that your emulator build supports.
- **Clock** and **Banked RAM** offer standard values. **Advanced hardware** enables custom clock and RAM overrides.
- You can also set display scale, fullscreen, GIF output, SD card image, host filesystem root, ROM, run after loading, and extra arguments.
- Check the arguments preview before saving. For a compatible serial-network fork, use the fork’s ROM and DLLs and put `-serialcard` in **Extra arguments**.
