source "https://rubygems.org"

# Render installs the Ruby in .ruby-version (3.3.x). The range below also
# allows the 3.2 used on local Windows machines; sass-embedded needs >= 3.2.
ruby ">= 3.2", "< 3.5"

gem "jekyll", "~> 4.0"
gem "listen", "~> 3.7"
gem 'ffi', '~> 1.15'

# Windows-only file watcher; skipped on Render's Linux build
gem "wdm", ">= 0.1.0", install_if: -> { Gem.win_platform? }
