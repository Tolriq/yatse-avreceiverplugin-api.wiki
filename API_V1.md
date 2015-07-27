# API version 1.0

To implement an Audio/Video receiver plugin for Yatse you need to include the API.

You can either clone this repository and generate an aar file (```gradlew :api:bundleRelease```) to include in your own fresh project.

Or you can clone this repository and edit the sample plugin to have a working base to start with.

Currently aar files does not allows automatic javadocs loading.

## Minimal setup

A working plugin needs :
* An unique ID (UUID v4) that will identify this plugin.
* An exported service that extends AVReceiverPluginService and implements the needed functions.
* An exported activity that allows users to configure the plugin for a given Media Center.
* The needed configuration in the AndroidManifest.xml (See [Manifest.xml](https://github.com/Tolriq/yatse-avreceiverplugin-api/blob/master/sample/src/main/AndroidManifest.xml)).