# Install Sufni

Choose the instructions for what you have. If someone sent you the app, you can skip the build tools. If you have the GitHub **Source code** archive, use the source instructions.

## If you received a built copy

| Computer | What to do |
| --- | --- |
| Mac | Use the build for your processor. Check **Apple menu → About This Mac** if unsure. Copy the complete `Sufni.App.macOS.app` bundle to Applications and open it. This version targets macOS Tahoe 26 or newer. |
| Windows | Extract the entire distribution to a folder, then run `Sufni.App.Windows.exe` there. Keep the libraries and subfolders beside it. A self-contained build includes its .NET runtime. If a framework-dependent build asks for .NET, install the runtime version it requests. |

Use a build you trust. If macOS refuses to open the copy, check that it was signed for distribution and that you have the right architecture. Ask the person who built it for a compatible copy.

## If you are building from source

Check the [release list](https://github.com/MoridinBG/Sufni.app/releases) for packaged builds. You can build directly from the [source repository](https://github.com/MoridinBG/Sufni.app) without a release.

1. Choose **Code → Download ZIP** and extract it, or clone the repository with Git.
2. Install the [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0). The project selects **11.0.100** or a later patch in the **11.0.1xx** band. The runtime alone cannot build the app.
3. Open Terminal on macOS or PowerShell on Windows in the extracted folder containing `global.json` and `Sufni.Desktop.sln`. Run `dotnet --version` there. Resolve an SDK selection error before continuing.
4. Use the commands for your computer below. The first build downloads packages.

### Windows

```powershell
dotnet run --project Sufni.App/Sufni.App.Windows/Sufni.App.Windows.csproj -c Debug
```

After the build you can also run `Sufni.App/Sufni.App.Windows/bin/Debug/net11.0-windows/Sufni.App.Windows.exe`. The Windows build includes the video playback libraries.

### macOS

You need Xcode 27.2 for the Apple workload used by this checkout. Open Xcode to finish its setup. The project requests an **Apple Development** signing identity, so a source build also needs a matching certificate and private key on this Mac. If signing fails, check your Apple account and development certificate in Xcode.

Install the macOS workload once.

```sh
dotnet workload install macos
```

**Apple silicon** is the default.

```sh
dotnet build Sufni.App/Sufni.App.macOS/Sufni.App.macOS.csproj -c Debug
open Sufni.App/Sufni.App.macOS/bin/Debug/net11.0-macos/osx-arm64/Sufni.App.macOS.app
```

**Intel Mac** builds use a different runtime and output folder.

```sh
dotnet build Sufni.App/Sufni.App.macOS/Sufni.App.macOS.csproj -c Debug -r osx-x64 -p:RuntimeIdentifier=osx-x64
open Sufni.App/Sufni.App.macOS/bin/Debug/net11.0-macos/osx-x64/Sufni.App.macOS.app
```

For another revision, check its [build guide](https://github.com/MoridinBG/Sufni.app/blob/main/docs/BUILD.md) and [SDK selection](https://github.com/MoridinBG/Sufni.app/blob/main/global.json).

## Check the first launch

Look for **Sessions**, **Setups**, **Bikes** and **Live**. An empty library and a blank workspace are normal on first launch. You can create a bike before connecting the recorder.

If you plan to use discovery or phone sync, allow Sufni to communicate on your local network when prompted. The screens in this guide use **Workspace**. If the app shows the compact layout, open the drawer and switch to **workspace**.

**Next** · [Prepare the recorder and make a short test file](https://github.com/MoridinBG/Sufni.app/wiki/Your-first-recording)
