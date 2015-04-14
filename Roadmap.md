# Roadmap for future features


## Major

1. Change the signature of IRoutePatternSetter::binding($alias, $pattern, $defaultValue = null, $delimiter = ':')

1. rename initModules and addModule ot registerModules and registerModule.

1. refactor ModuleFactory and set the cache in a service out of the class.

## Minor

1. Proccessing class:
See doc in README for pre and post process

1. Error handler:
See doc in README for error handling

1. IRoutePatternSetter::default($alias, $defaultValue):
Set default value for the binding of a route

1. IRoutePatternSetter::as($name):
Give a name to a route. Must be unique by route. Then this interface should change of name in a Major release => IRouteSetter.

1. RouteResolver / UrlGenerator:
New class/function that gives an uri from a route name and optionnal binding values. + encodeUrl?

1. AppController::to($routeName, array $flashes = [], array $headers = []):
Redirect to a specific route.

1. FileResponse class:
New class for returning a file in donwloading. __construt($fileContent, $fileName, $mime)

1. Services builder:
to deleguate the service creation currently in Application.

1. Catch the warning of RouteFinder.
