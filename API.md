# Introduction
Currently, the Api module provides only some interfaces for you to provide the implementations.
Alternatively, you may also use the plugin libraries which come with the default implementation using cloud services.

## Api implementation plugins
[Firebase API implementation](https://www.npmjs.com/package/yuni-chanz-react-firebase)

[AWS API implementation](https://www.npmjs.com/package/yuni-chanz-react-aws)

To use these plugins, simply install them through `npm` or `yarn`. Ensure this core package (yuni-chanz-react) and all the peer dependencies have been installed. You can check each package's `package.json` to check what peer depedencies there are.

## Example usage of Api module
https://github.com/jerryrox/yuni-chanz-react-demo/tree/develop/src/api

## About "streamable api"
It is a similar concept to what DynamoDB Streams and Firestore Snapshots represent. Api streams should able to listen to changes in some data source and report them to a `Bindable` field "streamedData".