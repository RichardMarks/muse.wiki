## Changing Java Version on M1

### Java SDK 8

```bash
cd /Library/Java/JavaVirtualMachines/
sudo mv ./* ../
cd ~/Library/Java/JavaVirtualMachines/
mv ./* ../
brew install --cask adoptopenjdk/openjdk/adoptopenjdk8
cd /path/to/your-react-native-app/android
./gradlew clean
cd ..
npx react-native doctor
press "f" to fix issues
press "Enter" to exit
```

### Java SDK 11 for M1 via Azul

```bash
cd /Library/Java/JavaVirtualMachines/
sudo mv ./* ../
cd ~/Library/Java/JavaVirtualMachines/
mv ./* ../

```

You can go to the [Azul downloads](https://www.azul.com/downloads/?version=java-11-lts&os=macos&architecture=arm-64-bit&package=jdk)

- Download the [dmg from here](https://cdn.azul.com/zulu/bin/zulu11.52.13-ca-jdk11.0.13-macosx_aarch64.dmg)
