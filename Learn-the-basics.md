# Learn the basics
## How does APNM work?
The `.APNM` file uses a sudo-language that is called by the API and turned into usable data for the application. In a future update to the API the sudo-language in the manifest file will be turned into a true language that can be used in multiple files other than just the manifest and will provide a better development experience for development. The API then takes that data and locates the files mentioned in the manifest file such as the `index.html` file and the icon file. Then the API generates the appropriate _Window or UI-Element_ for the plugin. The _Window or UI-Element_ is then populated with the visual objects created or mention by the code the developer included. Now the API implements the _Window or UI-Element_ in the application itself.
## Where are the runtimes located?
You can find the runtimes on the [release page](https://github.com/JTechMe/APNM-Framework/releases).
## Where should I keep the runtimes on my local machine?
The DLL should be located in the build directory of your application.
## How should the manifest file be formatted?
Learn about this [here](https://github.com/JTechMe/APNM-Framework/blob/master/APNM%20Manifest%20How-To.md).