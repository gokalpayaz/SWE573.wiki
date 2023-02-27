### What is AvaloniaUI?
https://avaloniaui.net/

With the help of the cross-platform UI framework AvaloniaUI for.NET, programmers may design desktop applications that work with Windows, macOS, Linux as well as mobile platforms (iOS, Android). A robust collection of controls, a flexible layout system, and a modern, responsive user interface are all part of its design. As most widely used .NET desktop projects such as WPF and WinForms can only work within Windows OS. Ability to work cross-platform is one of the most important advantegous of Avalonia.
![image](https://user-images.githubusercontent.com/73962626/221687073-aaa38ad1-da6b-4b8d-87d7-def30c283fc5.png)


### Features
* Avalonia is a cross-platform UI that can run on Windows, macOS, Linux, iOS, Android.
* just like WPF, AvaloniaUI uses XAML (eXtensible Application Markup Language) to interpret UI code which makes it easy and flexible to create sophisticated layout.
* The framework provides a highly flexible styling system that allows developers to customize the appearance of controls, including their layout, colors, and fonts.
* As with the existing .NET desktop projects, AvaloniaUI supports data binding which is a powerful concept that allows developers to create commands and attach them to UI controls. This makes it easy to implement common UI interactions like button clicks and keyboard shortcuts.
* Another powerful feature of AvaloniaUI is it's powerful animations support. With Avalonia UI, developers can create animations that are treat to eyes.
* The framework is designed to support high DPI displays, ensuring that UI elements look sharp and crisp on high-resolution screens.


### Showcases
Some Showcases (taken from https://github.com/AvaloniaUI/Avalonia#readme)

![ezgif com-video-to-gif (1)](https://user-images.githubusercontent.com/73962626/221692018-f6c765cf-fdd2-486d-b609-edd457aced06.gif)

### Getting Started
## Install AvaloniaUI Templates
Avalonia UI templates can be installed using the Visual Studio PM (Package Manger) Console with the following code:

`dotnet new -i Avalonia.Templates`

## Create a new AvaloniaUI application
A new application can be created either by 

* Using Visual Studio->Create anew project->Avalonia Application

![image](https://user-images.githubusercontent.com/73962626/221693144-548d1d03-0051-4f59-becf-1d8df3112cf9.png)

* Or by executing the command below:

`dotnet new avalonia.mvvm -n MyAvaloniaApp`

To run the application, following command can be executed:

`dotnet run --project MyAvaloniaApp`
