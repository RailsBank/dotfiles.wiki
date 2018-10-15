## Setup Mac for user
1. Create user account for main user (firstname). Make an admin. Set initial password and remember this.
1. Login as user (takes a bit of time). Skip Apple account setup.
1. Start iTerm and `cd ~/Downloads && curl https://raw.githubusercontent.com/RailsBank/dotfiles/master/.macos -o macos`
1. `chmod 755 ~/Downloads/macos`.
1. execute `~/Downloads/macos` (follow the script prompts)
1. Install Homebrew `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

## Install Chrome etc extensions: include
1. Ghostery (default to block new, no purple notifications, annoying things off)
1. LastPass
1. AdBlock Plus
1. OneTab?
1. JSON Viewer
1. Gmail syntax highlighting
1. MultiPass for HTTP basic authentication
