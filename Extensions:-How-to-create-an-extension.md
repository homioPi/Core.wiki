# Creating a repository
To create an extension, you need to [create a Github repository](https://docs.github.com/en/get-started/quickstart/create-a-repo). The repository needs to meet the following requirements:

- The visibility must be set to public.
- The [`homePi_extension.json`](#the-homepi_extensionjson-file) manifest file must be located in the root of repository's default branch. 
- All [required fields](#the-homepi_extensionjson-file) in the manifest file must be specified.
- It must to be classified with the topic [\#homepi-extension](https://github.com/topics/homepi-extension).

More information about the manifest file can be found [here](#the-homepi_extensionjson-file). Extensions can add both [features](#features) and [hooks](#hooks), more information about them can be found below.

# Features
Features add new things to homePi, such as dashboard widgets or settings:
- [[dashboard/widgets|Dashboard: How to create a widget]] - Contains new widgets, which the user can add to their dashboard.
- settings/settings - Contains new settings.
- pages/pages - Contains new pages to add.
- devices/handlers - Contains new device handlers which will help the user to control their devices.

# Hooks
Hooks are called when a certain event occurs, for example the change of a device's value:
- devices/value_changed - Called when the value of a device was changed.
- recordings/recorded - Called when the value of a sensor was recorded.

# The homePi_extension.json file
The `homePi_extension.json` file lets homePi know more about the extension. All fields are listed below. Those marked with an asterisk (*) are required.

### name*
string - A string to identify the extension.\
note - Needs to be at least 5 characters in length.

### description
string - A brief explanation about the extension.\
default - name

### features
array - An array containing all features of the extension.\
default - []

# File structure
```
extension/
├── assets/
│   └── locale/
│       └── en_US.json
├── features/
│   ├── dashboard/widgets/
│   │   └── ...
│   ├── devices/handlers/
│   │   └── ...
│   ├── pages/pages/
│   │   └── ...
│   └── settings/settings/
│       └── ...
├── hooks/
│   └── devices/value_change/
│       └── ...
├── LICENSE
├── README.md
└── homePi_extension.json
```