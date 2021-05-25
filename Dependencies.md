# Introduction
Possibly a perverted way of using React Context API but hey, it works!

## Example project
https://github.com/jerryrox/yuni-chanz-react-demo/tree/develop/src/ui

Specifically, see UIRoot.ts

## DependencyContainer
Simply contains the application dependencies and provides a context value used for injecting those dependencies into the DOM tree. A typical usage would involve this flow:
```
... (Instantiate your dependencies above)

// Then chuck them into the container.
const container = new DependencyContainer({
    navigation,
    apiProvider,
    loginViewModel,
    registerViewModel,
    ...
});
container.initialize();
```
The dependencies must derive from `BaseBloc` class which can be found in bindable-bloc package. When the dependency container's `initialize()` method is called, the inner dependencies' `initialize()` will be called as well. The container's `isInitializing` bindable flag represents whether the dependencies are still being initialized.

Therefore, you can bind to this flag and display a "loading overlay" while it is true. The demo application above shows how this is achieved.

## DependencyContext
This is simply a React Context which you can inject the dependencies with. For example:
```
const container = new DependencyContainer({
    ...
});
container.initialize();

const MyRoot = () => {
    ...

    return (
        <div>
            <DependencyContext.Provider value={container.contextValue}>
                ...
            </DependencyContext.Provider>
        </div>
    );
};
```

## useBloc
To use the dependencies provided by the context, you just need to call `useBloc` hook within any component under this context. For example, if you want to retrieve the dependency of type `Navigation`, you could do this:
```
const MyComponet = () => {
    const navigation = useBloc(Navigation);

    return (
        ...
    );
};
```