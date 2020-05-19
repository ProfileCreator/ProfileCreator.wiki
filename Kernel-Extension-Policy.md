The Kernel Extension (KEXT) policy payload whitelists either all KEXTs from a given Team ID, or only those select bundle identifiers. Because you have the ability to supply more than one allowed bundle ID, this preference is an `array of strings`, and unfortunately this does not render properly from within a dictionary in ProfileCreator.  As a result, it is not currently possible to manually enter these values into the `AllowedKernelExtensions` key.

However, you can still import KEXTs and get them to render properly. Either drag-and-drop the KEXT files into the window or click the import button and navigate to the KEXT you wish to add.

See [this issue for more info](https://github.com/ProfileCreator/ProfileCreator/issues/203).