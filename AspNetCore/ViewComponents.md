# View Components

View components are sub controller actions that can be shared between views.
They take parameters, and have their own view.

The view files should be in ...\Views\Shared\Components\ViewComponentName

If no name is given in the call to this.View, the default view file name is default.cshtml

## controller

A view component is an instance of the class `ViewComponent`.

It must implement either `public IViewComponentResult Invoke(/*parameters as required like an action*/)` 
or `public async Task<IViewComponentResult> InvokeAsync(/*parameters as required like an action*/)`

The class can have a constructor that can have parameters injected.

