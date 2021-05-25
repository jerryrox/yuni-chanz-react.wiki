# Introduction
ViewModels enable you to write business logics and components to easily listen to state changes.

## Example project
https://github.com/jerryrox/yuni-chanz-react-demo/tree/develop/src/viewmodels

## Types
### BaseViewModel
This is the base class of all viewmodels. It internally handles logics such as initialization, disposal, and viewmodel response (discussed later).

To associate the viewmodel with your view, simply call the `useViewModel` hook in your view with parameter as the viewmodel's type. More about this will be discussed later.

There are two abstract methods that must be implemented by subclasses.
#### onShow
Called when the view associated with the viewmodel has been mounted. It can perform asynchronous calls to give a sense of "initializing". In your view, you can visually represent this initialization state using `isInitializing` flag of this class.
```
const MyView = () => {
    const model = useViewModel(MyViewModel);

    const isInitializing = useBindable(model.isInitializing);

    return (
        ...
    );
};
```

#### onHide
Called when the associated view is being unmounted. Here is a good place to stop any requests, unbind events, etc.

### RoutedViewModel
Extended version of `BaseViewModel` which assumes the aid of react-router-dom features. You'd want to use this viewmodel as base if the view should be displayed in response to routing. For example, you'd want to display `LoginPage` view when the route is `/login`, or `RegisterPage` when route is `/register`.

Assuming your views are correctly placed within the react-router-dom's `Router` component with the correct `Route`s, your view's structure can look like this:
```
const LoginPage = () => {
    useRoutedViewModel(LoginPageVM);

    return (
        ...
    );
};
```
`useRoutedViewModel` also invokes `onRouteParams` event upon:
1. Right after the onShow is called.
2. Url path parameter is changed.
3. Url query parameter is changed.
This allows your viewmodel to handle logics for when the url parameters have been changed for some reason. Simply override the `onRouteParams` method in your viewmodel class if you need such functionality.

More about `useRoutedViewModel` will be discussed later.

### ExplicitViewModel
Extended version of `BaseViewModel` for views that you want to have them persist in the DOM tree regardless of state, and toggle them on/off when you need them.

An example use case of this could be for Material UI Dialogs. MUI Dialog display state is controlled by `open` prop. Because of this design, one could render the dialog within each route where it'll be used in. Another way would be to keep them out of routing context and persist in the DOM tree, while controlling `open` state with global state or similar.

The `ExplicitViewModel` abstracts the latter design to allow controlling the display state of the view with simply `show()` and `hide()` methods. You can also pass parameters to `show()` if you need to. Similar to `RoutedViewModel`, you can receive these show parameters via `onShowParam()` event.

Unlike `RoutedViewModel`, you'd only need to use `useViewModel` hook to associate the viewmodel with your view.

The viewmodel's lifecycle methods rely on `useEffect` hook of React. And, because views that persist in the DOM will never be unmounted during app usage, the `onShow()` and `onHide()` methods won't be called in the way we'd want. This is where we should use `ExplicitViewWrapper` component to wrap the concerning view.
```
<ExplicitViewWrapper viewModelType={MyDialogModel}>
    <MyDialog/>
</ExplicitViewWrapper>
```
This will ensure the methods will be called "correctly".

## Hooks
### useViewModel
Associates your view with the viewmodel so that your viewmodel's internal lifecycle methods `onMount()` and `onUnmount()` will be called upon view mount/unmounting. The hook also returns the instance of the viewmodel so you can interact with the model if needed.

IMPORTANT NOTE:  
When you want to retrieve the viewmodel from any of the inner components, call `useBloc()` instead. Calling `useViewModel` multiple times will result in the viewmodel's lifecycle methods being called multiple times.

### useRoutedViewModel
Performs the same functionality as `useViewModel`. In addition, it calls `onRouteParams` event when the url path/query parameters have changed. Recommended to use this hook over `useViewModel`, if your viewmodel derives from `RoutedViewModel`.