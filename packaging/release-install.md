<!-- The start of every tagged release's notes (build.yml prepends it to GitHub's generated changelog). -->
## Install

One download per system, with everything inside (no .NET to install). Before the first send, set up the app
registration in your tenant as the [README](https://github.com/Harlock123/GraphMailSender#server-side-setup) describes.

- **Windows** (`win-x64`, `win-arm64`, `win-x86`): unzip and run `GraphMailSender.exe`.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar and open `GraphMailSender.app` (drag it to Applications if you like). It isn't signed with an Apple developer ID, so the first time macOS won't open it ("Apple could not verify GraphMailSender is free of malware"): choose **Done**, then open **System Settings › Privacy & Security**, scroll down to the note about GraphMailSender and click **Open Anyway** (and **Open Anyway** again, with your password). After that it opens like any other app. If macOS says instead that it "is damaged and can't be opened", it isn't: in Terminal, in the folder the app is in, clear the download mark once, then open it:
  ```bash
  xattr -dr com.apple.quarantine GraphMailSender.app
  ```
- **Linux** (`linux-x64`, `linux-arm64`, `linux-arm`): untar and run `./GraphMailSender`. To put it in the app launcher with its icon, run `./GraphMailSender install-desktop` once (`uninstall-desktop` takes it out).
