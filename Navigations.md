# Introduction
Navigation provider based on react-router-dom.

The `Navigation` class derives from `BaseBloc`, allowing it to be injected to components via `DependencyContext`. It may be redundant to have a separate class when you can simply use `useHistory`. However, it easily allows interaction with `history` object in other dependencies where `useHistory` cannot be called.

You may notice there is `setHistory` method in the class. By default, `Navigation` would have no reference to the router history and therefore, must be assigned from somewhere. `NavigationService` is a component that will assign this for you automatically. All you need to do is to include it right under the router context.
```
const MyRoot = () => {

    return (
        <div>
            <HashRouter>
                <NavigationService/>
                
                ...
            </HashRouter>
        </div>
    );
};
```

## useQueryParams
This is a hook that returns the query parameter of the current router. The library uses it to empower `useRoutedViewModel`, but you may just use it as-is. The returns value is a type of [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)

## Example project
https://github.com/jerryrox/yuni-chanz-react-demo/tree/develop/src/ui

See how the `Navigation` instance is created and usage of `NavigationService` within `HashRouter` context.