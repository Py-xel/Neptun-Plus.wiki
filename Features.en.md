# Features and settings

> You can find out more about all the features and settings of **Neptun Plus** on this page.

> [!TIP]
> Within the extension, a tooltip icon appears next to each option and briefly explains the purpose of the setting.

## Status indicator

Once the extension has been successfully installed and we are on a supported university's Neptun platform, a **status indicator** appears on the login page.

![StatusIndicator](assets/docs_status_indicator_en.png)

After logging in, this **status indicator** moves to the upper-right corner next to the profile.

## Interface

The interface settings are primarily designed to improve the user experience on the Neptun interface.

![Interface](assets/docs_popup_interface_en.png)

### Hide banner notifications

Banner notifications appear at the top of the interface to inform users about important tasks.

This setting hides those notifications.

### Hide message notifications

Message notifications on Neptun appear in three different places.

- In the upper-right corner, next to the profile name.
- In the dropdown window from the profile.
- On the home page, on the `Messages` card.

This setting hides those message notifications.

### Show all items in lists

On Neptun, the number of items displayed in lists is limited to 10. This means that if a list contains more than 10 items, the user must click the `Load more` button to load another 10 items.

This setting automatically expands all lists, so every item is displayed at once.

### File downloader

Downloading files via Neptun has several shortcomings. When a file download is initiated, Neptun does not provide any feedback that the download has started. Moreover, even if the download does start, it runs in the background, so the user has no idea how far along it is.

The extension adds a file downloader at the bottom of the screen. This downloader has three state:

**Collapsed:**

![Collapsed](assets/docs_content_script_file_downloader_collapsed.png)

**Half expanded:**

![HalfExpanded](assets/docs_content_script_file_downloader_half_expanded.png)

**Fully expanded:**

![Expanded](assets/docs_content_script_file_downloader_full_expanded_en.png)

The `half expanded` state replaces the `collapsed` state when a download is started. In that case, the currently active download is shown. This means the downloader does not need to be opened each time we want to check a file's download progress.

Since the downloader is positioned at the bottom center of the screen, the previously displayed download action button is moved to the right.

### Shortcuts

The shortcuts feature displays a list of user-defined links in a pop-up window on the left side of the screen.

![Shortcuts](assets/docs_content_script_shortcuts_en.png)

In settings, you need to specify an icon of your choice, a name, and a link.

![Shortcuts](assets/docs_popup_interface_shortcuts_en.png)

The link can be specified in two ways:

- Absolute path: `neptun.UNIVERSITYID.hu/hallgato/calendar` → takes you to the calendar.
- Relative path: `calendar` → takes you to the calendar.

> [!CAUTION]
> If a link is specified using an absolute path, make sure the address is precise, as the root paths vary between universities.
>
> For example, `document library` at two different universities:
>
> `https://neptun.uni-obuda.hu/ujhallgato/document-library`
> `https://neptun.gde.hu/hallgato/document-library`
>
> It is recommended to use relative paths, because the extension always uses the current root path. This ensures that the same shortcuts work across different universities.

## System

The system settings are designed to make communication with Neptun servers easier.

![System](assets/docs_popup_system_en.png)

### Infinite session

Neptun terminates users' sessions after a set period of time. This feature extends that period indefinitely.

![InfiniteSession](assets/docs_content_script_infinite_session.png)

To do this, the extension needs to transmit the same personal data that the platform sends by default when it extends the session due to user activity.

For data protection reasons, however, this feature can only be enabled if you agree to allow the extension to transmit the following data:

- ip address
- cookies
- accessToken
- user-agent (browser used)
- platform (operating system used)

### Auto-fill login credentials

To have your login credentials automatically filled in, you need to provide three pieces of information:

- Login name
- Password
- University

![AutoLogin_Popup](assets/docs_popup_auto_login_en.png)

> [!CAUTION]
> Saved credentials are stored locally in the browser without encryption. This feature should only be used on a computer to which no one else has access.

Once the login credentials have been saved, they appear on the login page. After clicking the button there, the required fields are filled in automatically, and the extension clicks the `Log in` button for you.

![AutoLogin_ContentScript](assets/docs_content_script_auto_login_en.png)

### Info

A list of the universities supported by the extension can be found here.

![Info](assets/docs_popup_info_en.png)

You can read more about university support [here](UniSupport.en.md).

## Settings

The extension's settings can be found here.

![Settings](assets/docs_popup_settings_en.png)

### Hide hints for settings

This setting hides the hint icons that appear next to an option.

### Log file

The extension stores any errors that occur in a log file (`log.txt`). Its contents can be deleted or exported.
