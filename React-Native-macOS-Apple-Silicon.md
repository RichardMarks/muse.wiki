# React Native macOS Apple Silicon Woes

### Woe #1 - `/Library/Ruby/Gems/2.6.0/gems/ffi-1.15.3/lib/ffi/library.rb:275: [BUG] Bus Error at 0x000000010056c000 ruby 2.6.3p62 (2019-04-16 revision 67580) [universal.arm64e-darwin20]`

```
sudo arch -x86_64 gem install ffi
```

### Woe #2 - `xcrun: error: SDK "iphoneos" cannot be located`

```
sudo xcode-select --switch /Applications/Xcode.app
```

### Create Project using TypeScript

```
npx react-native init AwesomeApp --template react-native-typescript
```

### Run Pod Install from App Root Directory

```
npx pod-install
```

