## Setup Mac for user
1. Create user account for main user (firstname). SysPrefs/Users & Groups then click 🔒at bottom left. Make an admin. Set initial password and remember this.
1. Login as user (takes a bit of time). Skip Apple account setup.
1. Open this page in Chrome… (https://github.com/RailsBank/dotfiles/wiki -- step 3)
1. Start Terminal/iTerm (Cmd-Space) and copy and paste
    1. `cd ~/Downloads && curl https://raw.githubusercontent.com/RailsBank/dotfiles/master/.macos -o ~/Downloads/macos`
    1. `chmod 755 ~/Downloads/macos` 
    1. `~/Downloads/macos` (follow the script prompts)

1. Install Homebrew `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
1. Update dock settings SysPrefs/Dock (Switch off 'automatically hide')
1. Update international settings SysPrefs/Language & Region/Advanced (metric, short date, en-gb)
1. Set screensaver (SysPrefs/Desktop & Screensaver) to lock after 5 mins and require password
1. Set Nightmode SysPrefs -> Display -> Night Shift
1. Set screen to lock by CmdL -- https://maclovin.org/blog-native/2017/high-sierra-set-a-global-shortcut-to-lock-screen
1. Set-up global `.gitignore`: https://github.com/github/gitignore/blob/master/Global/macOS.gitignore (download and save as `~/.gitignore`)

## With colleague, after they sign-in to Chrome… install these extensions chrome://extensions
1. Ghostery (default to block new, no purple notifications, annoying things off)
1. LastPass
1. AdBlock Plus
1. OneTab?
1. JSON Viewer
1. Gmail syntax highlighting
1. MultiPass for HTTP basic authentication
