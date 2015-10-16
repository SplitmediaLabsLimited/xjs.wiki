# XSplit JS Framework

Welcome to the Wiki. This is where we outline our software roadmap for those interested in upcoming features.

If you're interested in learning how to use the framework, please visit our [Github Page](xjsframework.github.io) instead.

## Roadmap

**0.8.0** - estimated delivery: October 21, 2015
* improved support for authentication to external services using dialogs
  * bugfixes to the Dialog module
  * browser cookie clearing
* getting font list
* basic support for screen regions / flash items / media items (specifically, this is at the type-detection level through the `getItems()` call: this will allow you to properly set properties of the above items if they already exist)
* saving/loading Extension Plugin configurations
* basic DLL support
  * basic framework-level function call for DLLs in the ScriptDlls folder
  * documentation on existing DLL calls and notes on how to make DLLs
* extensible search functions
* modified search by name function to allow safest way of name comparison

**0.9.0** - no estimate for delivery yet
* improved support for items:
  * adding of screen regions, images, and other media items to the stage
  * additional functionality for media items (playback/syncing methods) 