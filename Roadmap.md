# Roadmap for future features


## Major

1. Change the signature of IRoutePatternSetter::binding($alias, $pattern, $defaultValue = null, $delimiter = ':')

1. rename initModules and addModule ot registerModules and registerModule.

1. refactor ModuleFactory and set the cache in a service out of the class.

1. IRoutePatternSetter::as($name):
Give a name to a route. Must be unique by route. So we need the Route instead of the RoutePattern un the Adapter.
This interface should also change of name => IRouteSetter.


## Minor

1. Proccessing class:
See doc in README for pre and post process

1. Error handler:
See doc in README for error handling

1. IRoutePatternSetter::namespace($namespace):
Prepend a directory to the uri of the RoutePattern.

1. IRoutePatternSetter::group(array $routePatternSetters):
return a new object Group that impements IRoutePatternSetter and is just a composite. 

1. IRoutePatternSetter::default($alias, $defaultValue):
Set default value for the binding of a route.

1. RouteResolver / UrlGenerator:
New class/function that gives an uri from a route name and optionnal binding values. + encodeUrl?
Need the route name.

1. AppController::to($routeName, array $flashes = [], array $headers = []):
Redirect to a specific route.
Need the RouteResolver.

1. FileResponse class:
New class for returning a file in donwloading. __construt($fileContent, $fileName, $mime)

1. Services builder:
To deleguate the service creation currently in Application.

1. Catch the warning of RouteFinder.
