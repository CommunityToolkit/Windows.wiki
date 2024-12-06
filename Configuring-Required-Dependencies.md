The following dependencies are required for building the Windows Community Toolkit repo and sample app:

* [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) with UWP, WinAppSDK and .NET workloads
  * You'll also need to check the C++ (v142) Universal Windows Platform tools option under the UWP workload

* [Windows SDK October 2018 Update 17763](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/)

* [Windows SDK May 2019 Update 18362](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/)

* [.NET 8 SDK](https://dotnet.microsoft.com/download/visual-studio-sdks)


## Prerequisites
### [Install Visual Studio](https://visualstudio.microsoft.com/downloads)
Install Visual Studio 2022 and up.

### Install Visual Studio dependencies
1. Run "Visual Studio Installer"
2. Select "Modify" on "Visual Studio"
3. Check ".NET desktop development"
4. Check "Universal Windows Platform development"
5. Under "Installation details/Universal Windows Platform development" 
   1. Check the the "Windows 10 SDK (10.0.19041.0)" is checked

### Install SDKs
1. Download and install [.NET 8](https://dotnet.microsoft.com/download/visual-studio-sdks) if you don't have it.
2. If you are building cross platform, run [uno-check](https://platform.uno/docs/articles/external/uno.check/doc/using-uno-check.html?tabs=windows) to ensure you have the correct workloads installed.

## Optional
 - [XAML Styler VS Extension](https://marketplace.visualstudio.com/items?itemName=TeamXavalon.XAMLStyler): formats XAML source code based on a set of styling rules.

