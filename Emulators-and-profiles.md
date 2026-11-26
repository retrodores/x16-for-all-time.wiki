# Emulators and profiles

## Manage X16Emu builds

Use **Install or update** to install official X16Emu Windows releases into separate version folders. You can also use **Register existing** to select an unpacked folder or an executable. **Edit emulator** changes the display name or executable, and lets you select whether the build supports standard X16Emu options.

**Overwrite existing installation** replaces the selected emulator folder. If replacement or registration fails, the launcher attempts to restore the original folder. **Remove from list** removes the registration. The confirmation also offers a separate option to delete the directory and its contents. Programs tied to a removed build keep their options and can be reassigned.

## Configure profiles

Each emulator has a **Default** profile. A managed X16Emu install also creates 24 presets covering 65C02 and 65C816 at 2, 4, and 8 MHz with 512, 1024, 1536, or 2048 KiB of banked RAM. These presets and newly created defaults use 2× display scale. From the profile list you can add, edit, duplicate, delete, or choose another profile as the default. Prefilling a program or Start defaults from a profile copies the values into that configuration. Later changes to the profile apply when you select it again. The launch settings picker displays up to eight rows at a time and shows equivalent settings only once.

- **CPU** offers emulator default, **65C02**, and **65C816**. Select a CPU that your emulator build supports.
- **Clock** and **Banked RAM** offer standard values. **Advanced hardware** enables custom clock and RAM overrides.
- You can also set display scale, fullscreen, GIF output, SD card image, host filesystem root, ROM, run after loading, and extra arguments.
- Check the arguments preview before saving. To use serial networking, select R49 Win64 and check **Install Serial/Network overlay**. Profiles for this build have **Enable serial card** checked by default.
