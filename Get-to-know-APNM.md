# Get to know APNM
## What is APNM?
APNM is a plugin framework to make easily accessible plugins for your application. APNM makes Web Add-Ons easy to make using simple _HTML, XML, JS, and APNM_ files. Integrated Extensions aren't yet supported but they will soon be just as easy to make and integrate using _HTML, XML, JS, JAVA, C#, C++, and APNM._
## Why use APNM?
APNM is simple and easy to use while offering customization and extendable abilities.
## What platforms can APNM be used on?
At the moment, just **Windows** with **.NET**. Although development for **Android APNM** is in the making.
### The list of supported platforms:
* Windows **with .NET** [APNM.NET]{https://github.com/JTechMe/APNM-Framework-dotNET}
* Windows **Universal 10** [APNM-PCL]{https://github.com/JTechMe/APNM-Framework-PCL}
* Windows **Phone 8.1** [APNM-PCL]{https://github.com/JTechMe/APNM-Framework-PCL}
* Xamarin.Android [APNM-PCL]{https://github.com/JTechMe/APNM-Framework-PCL}
* Xamarin.iOS [APNM-PCL]{https://github.com/JTechMe/APNM-Framework-PCL}

### The list of planned platforms
* Android **Java**
* Windows **without .NET**

### The list of unplanned but possible plateforms:
* OS X
* iOS
* OpenSUSE
* Ubuntu and Debian

## How did we get the name APNM?
**APNM** stands for **App Plugin Name Manifest**. It came about during the complete overhaul of the JumpGo plugins API. After creating a new manifest file for a plugin using the `.APNM` file exstension we decided to use APNM as the name for the entire API.
## How does APNM work?
The `.APNM` file uses a sudo-language that is called by the API and turned into usable data for the application. In a future update to the API the sudo-language in the manifest file will be turned into a true language that can be used in multiple files other than just the manifest and will provide a better development experience for development. The API then takes that data and locates the files mentioned in the manifest file such as the `index.html` file and the icon file. Then the API generates the appropriate _Window or UI-Element_ for the plugin. The _Window or UI-Element_ is then populated with the visual objects created or mention by the code the developer included. Now the API implements the _Window or UI-Element_ in the application itself.