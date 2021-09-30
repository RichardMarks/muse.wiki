# React Native Mac Setup

### Install Homebrew

- Install Homebrew if you do not have it installed
- **Follow the instructions on the [official site](https://brew.sh/)**

At the time of this writing, this will install Homebrew on your Mac:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installation, run the command:

```bash
brew doctor
```

and you should see `Your system is ready to brew`.

### Install Git

- Install git using Homebrew if you do not already have git installed.

Run the commands:

```bash
brew update
brew install git
```

The command `git --version` should give you message like `git version 2.31.1` or a later version.

### Install NodeJS

Use Homebrew to install `n` and use `n` to install NodeJS LTS

```bash
brew update
brew install n
n lts
```

### Install Ruby

Install `chruby` and `ruby-install` using Homebrew:

```bash
brew install chruby ruby-install
```

Install the version of Ruby that is compatible:

```bash
ruby-install ruby-2.7.2
```

If you have an Intel Mac:

```bash
echo "source /usr/local/share/chruby/chruby.sh" >> ~/.zshrc
echo "source /usr/local/share/chruby/auto.sh" >> ~/.zshrc
echo "chruby ruby-2.7.2" >> ~/.zshrc
```

If you have an M1 (Apple Silicon) Mac:

```bash
echo "source /opt/homebrew/opt/chruby/share/chruby/chruby.sh" >> ~/.zshrc
echo "source /opt/homebrew/opt/chruby/share/chruby/auto.sh" >> ~/.zshrc
echo "chruby ruby-2.7.2" >> ~/.zshrc
```

Source your rc:

```bash
. ~/.zshrc
```

Check the version:

```bash
ruby -v
```

It should say `ruby 2.7.2p137`

### Install Bundler

```
echo "gem: --no-document" >> ~/.gemrc
gem update --system
gem install bundler
number_of_cores=$(sysctl -n hw.ncpu)
bundle config --global jobs $((number_of_cores - 1))
```

### Install Fastlane

> [Fastlane](https://fastlane.tools/) The easiest way to build and release mobile apps.
fastlane handles tedious tasks so you don’t have to.

Create a `Gemfile` in the project root directory containing this:

```ruby
source "https://rubygems.org"

gem "fastlane"
```

Run this to install Fastlane.

```bash
bundle update
```

### Install Java

React Native requires at least the version 8 of the Java SE Development Kit (JDK).

You may download and install [OpenJDK](https://openjdk.java.net/) from [AdoptOpenJDK](https://adoptopenjdk.net/) or your system packager. You may also [Download and install Oracle JDK 14](https://www.oracle.com/java/technologies/javase-jdk14-downloads.html) if desired.

### Install Android Studio

[Download Android Studio](https://developer.android.com/studio/index.html)

While on Android Studio installation wizard, make sure the boxes next to all of the following items are checked:

- Android SDK
- Android SDK Platform
- Android Virtual Device

Then, click "Next" to install all of these components.

### Install Android SDK

Android Studio installs the latest Android SDK by default. Building a React Native app with native code, however, requires the **Android 10 (Q)** SDK in particular. Additional Android SDKs can be installed through the SDK Manager in Android Studio.

Select the "SDK Platforms" tab from within the SDK Manager, then check the box next to "Show Package Details" in the bottom right corner. Look for and expand the **Android 10 (Q)** entry, then make sure the following items are checked:

- Android SDK Platform 29
- Intel x86 Atom_64 System Image or Google APIs Intel x86 Atom System Image

Next, select the "SDK Tools" tab and check the box next to "Show Package Details" here as well. Look for and expand the "Android SDK Build-Tools" entry, then make sure that **29.0.2** is selected.

Finally, click "Apply" to download and install the Android SDK and related build tools.

### Install Android NDK

### Update environment variables in `.zshrc`

The React Native tools require some environment variables to be set up in order to build apps with native code.

Add the following lines to your `~/.zshrc` config file:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Run `source ~/.zshrc` to update your terminal with the changes.

Verify that `ANDROID_HOME` has been set by running `echo $ANDROID_HOME` and the appropriate directories have been added to your path by running `echo $PATH`
