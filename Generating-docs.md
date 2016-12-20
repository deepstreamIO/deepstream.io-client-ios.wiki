To generate html documentation for this repo please follow these steps:

1. Follow the steps for ` Prepare Objective-C package` in [Updating the Cocoapod](Updating the Cocoapod)

2. Download appledoc

    ```
    $ git clone git://github.com/tomaz/appledoc.git
    $ sudo sh install-appledoc.sh -t default
    ```
   
3. Generate the docs

    ```appledoc ~/swift/AppledocSettings.plist --output <path-to-output-to> <root-of-transpiled-files>```

For example: ``appledoc ~/swift/AppledocSettings.plist --output ~/docs ./build/j2objcOutputs/src/main/objc``

*Note:* Be sure to pass the input directory as the transpiled files only.