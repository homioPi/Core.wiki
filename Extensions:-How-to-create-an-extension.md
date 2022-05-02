# Creating a repository
To create an extension, you need to [create a Github repository](https://docs.github.com/en/get-started/quickstart/create-a-repo). The repository needs to meet the following requirements:

- The visibility must be set to public.
- The [`manifest.json`](#the-manifestjson-file) file must be located in the root of repository's default branch. 
- All [required fields](#the-manifestjson-file) in the manifest file must be specified.
- The repository must to be classified with the topic [\#homiopi-extension](https://github.com/topics/homiopi-extension).

More information about the manifest file can be found [here](#the-manifestjson-file). Extensions can add both [features](#features) and [hooks](#hooks), more information about them can be found below.

# Features
Features add new things, such as dashboard widgets or settings:
- [[dashboard/widgets|Dashboard: How to create a widget]] - Contains new widgets, which the user can add to their dashboard.
- settings/settings - Contains new settings.
- pages/pages - Contains new pages to add.
- devices/handlers - Contains new device handlers which will help the user to control their devices.

# Hooks
Hooks are called when a certain event occurs, for example the change of a device's value. When the hook is called, the constanst called `HOOK` contains the information about the hook. The available fields in this constant differ per group:

### devices
`string` device_id - Device id of the related device.\
`mixed` device_value - Current value of the related device.

### recordings
`string` device_id - Device id of the recorded device.\
`array` recording_data - Response from the recorded device's recording handler.

### pages
`string` page_id - Page id of the related page.

# The manifest.json file
The `manifest.json` file lets homePi know more about the extension. All fields are listed below. Those marked with an asterisk (*) are required.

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
└── manifest.json
```