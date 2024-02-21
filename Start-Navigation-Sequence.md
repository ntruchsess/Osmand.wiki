```mermaid
sequenceDiagram
    NavigationSession -->> NavigationSession: onStart
    NavigationSession -->> LandingScreen: onCreateScreen
    LandingScreen ->> SearchScreen: search action, [pushForResult]
    SearchScreen ->> RoutePreviewScreen: search result choosen, [pushForResult]
    RoutePreviewScreen ->> SearchScreen: klick start, [finish]
    SearchScreen -->> NavigationSession: startNavigation [method call]
    SearchScreen ->> NavigationScreen: [push by NavigationSession.startNavigation]
    SearchScreen ->> LandingScreen: [finish]
    NavigationScreen ->> NavigationScreen: stop action
    NavigationScreen -->> NavigationSession: stopNavigation [method call]
    NavigationSession -->> NavigationScreen: stopTrip [method call]
    NavigationScreen ->> NavigationScreen: [finish]
```

issue: dpad back on the NavigationScreen opens the LandingScreen, but doesn't stop the Navigation
