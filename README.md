# uchat-lib-avalonia

Prebuilt Avalonia UI assemblies for the uchat client, taken from the official NuGet packages. Only what a Windows x64 app needs: net8.0 (or netstandard2.0) assemblies, win-x64 native libraries and the Avalonia build files (XAML compiler targets).

Files are kept as they are inside each package, in `<PackageId>/<version>/` folders. Every package folder has its license file.

| Package | Version | License |
|---|---|---|
| Avalonia | 11.3.23 | MIT |
| Avalonia.Desktop | 11.3.23 | MIT |
| Avalonia.Themes.Fluent | 11.3.23 | MIT |
| Avalonia.Skia | 11.3.23 | MIT |
| Avalonia.Win32 | 11.3.23 | MIT |
| Avalonia.Angle.Windows.Natives | 2.1.25547.20250602 | BSD-3-Clause |
| MicroCom.Runtime | 0.11.0 | MIT |
| SkiaSharp | 2.88.9 | MIT |
| SkiaSharp.NativeAssets.Win32 | 2.88.9 | MIT |
| HarfBuzzSharp | 8.3.1.1 | MIT |
| HarfBuzzSharp.NativeAssets.Win32 | 8.3.1.1 | MIT |

Not included on purpose: Avalonia.Fonts.Inter (the app uses the system font), Avalonia.Native, Avalonia.X11, Avalonia.FreeDesktop and all macOS/Linux native files (the app runs on Windows only), Avalonia.Remote.Protocol and Avalonia.DesignerSupport (only needed by the XAML previewer).

Source: https://www.nuget.org
