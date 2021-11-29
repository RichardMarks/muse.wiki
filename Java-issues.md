### Changing Java Version on M1

```bash
cd /Library/Java/JavaVirtualMachines/
sudo mv ./* ../
cd ~/Library/Java/JavaVirtualMachines/
mv ./* ../
brew install --cask adoptopenjdk/openjdk/adoptopenjdk8
cd /path/to/bnapp/android
./gradlew clean
cd ..
npx react-native doctor
press "f" to fix issues
press "Enter" to exit
```