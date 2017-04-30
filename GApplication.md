# GApplication
This interface need to run your application. E.g. your Main class need implements GApplication interface to run application ([[First Application]])
### Field Summary
* **[[EngineConfig]] config** - this field contains all application settings ([[App]]). To update your settings after config changes you need write: GApp.app.updateSettings();

### Method Summary
* **onStart** - run when application is loaded