Welcome to the deepstream.io-client-ios wiki!

# Updating the Cocoapod

The DeepstreamIO Cocoapod depends on the transpiled Java codeo from [deepstream.io-client-java](https://github.com/deepstreamIO/deepstream.io-client-java).

## Prepare Objective-C package

1. Download the latest Java client.

    ```$ git clone git@github.com:deepstreamIO/deepstream.io-client-java.git```

2. Change directory into the Java repo

    ```$ cd deepstream.io-client-java```

3. Install Java

    ```$ chmod a+x ./scripts/installJava.sh && ./scripts/installJava.sh```

4. Install J2ObjC

    ```$ chmod a+x ./scripts/setupJ2OBJC.sh && ./scripts/setupJ2OBJC.sh```

5. Build the Java client and transpile to Objective-C

   ```$ ./gradlew -b build-prod.gradle```

5. Generate the DeepstreamIO.zip package

    ```$ chmod a+x ./scripts/prepareiOS.sh && ./scripts/prepareiOS.sh```

6. Append the version string to the .zip package, where X.Y.Z represent the semantic version of the package

    ```$ mv ./DeepstreamIO.zip ./DeepstreamIO-X.Y.Z.zip```

7. Upload the .zip package to S3

    ```$ aws s3 cp ./DeepstreamIO-X.Y.Z.zip s3://deepstream.io-client-ios/ --region=eu-west-2 --grants read=uri=http://acs.amazonaws.com/groups/global/AllUsers```

## Update the Podspec

With the latest transpiled Java client available on S3, we can now update the Cocoapod Podspec to allow users to download it.

More details can be found [here](https://guides.cocoapods.org/making/making-a-cocoapod.html) at the official Cocoapods documentation.

Please follow these steps:

1. Clone the latest iOS Client

    ```$ git clone git@github.com:deepstreamIO/deepstream.io-client-ios.git```

2. Edit the following line in the `DeepstreamIO.podspec` to reflect the new version string.

    ```s.version                   = "X.Y.Z"```

3. Check the Cocoapod is valid

    ```$ pod lib lint```

4. Take the release and push the changes to Github

    ```$ git add -A && git commit -m "Release X.Y.Z."
       $ git tag 'X.Y.Z`
       $ git push --tags```

5. Update the Cocoapod Trunk

    ```$pod trunk push DeepstreamIO.podspec```

Shortly after, you should be able to build a new project with the latest Cocoapod. 
You can validate the changes took place by visiting [this repo](https://github.com/CocoaPods/Specs/commits/master) and checking the commit history



 