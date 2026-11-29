# Hello, stranger

This is my small Firefox setup for a compact, dark browser interface. I made it for my Hyprland desktop while I was working on my Artix Linux rice. I wanted the browser to leave as much room as possible for the website itself, without hiding the controls I use every day.

The theme uses a Rose Pine inspired color palette. I keep the colors in one file so I can change the whole browser without hunting through several CSS files.

There are still some quirks and some colors to be fixed andalso some more corner radiuses to fix. The only time I used AI to group them it failed it's task and now the tab close buttons are a mess

## What it does

My `userChrome.css` changes the Firefox interface in a few ways:

- Puts the tabs, toolbar, and navigation controls on one compact top bar.

- Hides controls I do not use, including the titlebar buttons, bookmark star, extra URL bar buttons, and some menu items.

- Keeps the URL bar small and centers its text.

- Gives tabs, buttons, menus, panels, and the URL bar the same dark palette.

- Uses smaller tab widths so more tabs fit across the window.

- Keeps the browser chrome visible when the window loses focus.

- Uses short, subtle hover and active states instead of large bright blocks.

My `userContent.css` applies the background color to Firefox's blank page, new tab page, and home page.

I made the layout this way because I often have several windows open in Hyprland. I wanted the website area to stay useful without making the browser feel crowded.

## Files

```
userChrome.css      Firefox interface styling
userContent.css     Styling for Firefox's built-in pages
colorPalette.css    Shared colors and Firefox variables
```

Both CSS files import `colorPalette.css`, so keep the three files together.

## Installation

1. Open Firefox and enter `about:config` in the address bar.

1. Set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.

1. Open `about:profiles` and find the profile you use.

1. Click **Open Directory** next to **Root Directory**.

1. Create a folder named `chrome` if it does not already exist.

1. Copy `userChrome.css`, `userContent.css`, and `colorPalette.css` into the `chrome` folder.

1. Restart Firefox.

If the changes do not appear, check that the files are inside the active profile's `chrome` folder and that the preference is still set to `true`.

## Screenshots

I will add screenshots here so the changes are easy to see before installing the files.

### Full browser window

This should show the compact one-line layout, the reduced toolbar height, and several tabs open in a Hyprland window.

![Full Firefox window showing the compact layout](screenshots/full-window.png)

### Tabs and URL bar

This should show the tab widths, selected tab color, centered URL bar text, and the smaller controls around the address bar.

![Firefox tabs and URL bar](screenshots/toolbar-empty.png)
![Firefox tabs and URL bar](screenshots/toolbar-empty.png)

### Menus and panels

This should show the dark panel colors, menu hover state, borders, and rounded corners.

![Firefox menu and panel styling](screenshots/menu.png)

## Changing the colors

You can modify the color scheme by changing these values in `colorPalette.css`:

```css
:root {
  --bg:      #1a1625;
  --surface: #140f1d;
  --overlay: #100c18;
  --edge:    #0b0810;

  --text:    #c9bfe0;
  --muted:   #8173a0;

  --accent:  #a98bf5;
  --accent-2:#c792ea;
  --danger:  #eb6f92;
}
```

You can replace these values with colors from another theme and leave the rest of the CSS alone. The other variables in the file derive hover states, menu states, borders, and Firefox-specific colors from this small set.

The `--tint-low`, `--tint-mid`, and `--tint-high` values control how strong the accent colors look in the background states. You can raise them for brighter tabs and menus or lower them for a quieter interface.

## Notes

I made and tested this configuration with Firefox 161.0. Firefox's internal markup and variable names can change between versions. I set a few Firefox variables under more than one name where versions differ, but a future Firefox update can still require adjustments.

The hidden controls are intentional. If you need one again, remove its selector from the hidden elements section in `userChrome.css`.

This is a personal configuration rather than a universal Firefox theme. I expect to keep changing it as my desktop setup changes.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.
