```mermaid
sequenceDiagram
    NavigationSession -->> NavigationSession: onStart
    create participant LandingScreen
    NavigationSession -->> LandingScreen: onCreateScreen
    create participant SearchScreen
    LandingScreen ->> SearchScreen: search action, [pushForResult]
    create participant RoutePreviewScreen
    SearchScreen ->> RoutePreviewScreen: search result choosen, [pushForResult]
    destroy RoutePreviewScreen
    RoutePreviewScreen ->> SearchScreen: klick start, [finish]
    SearchScreen -->> NavigationSession: startNavigation [method call]
    create participant NavigationScreen
    NavigationSession ->> NavigationScreen: [push]
    destroy SearchScreen
    SearchScreen ->> LandingScreen: [finish]
    NavigationScreen ->> NavigationScreen: stop action
    NavigationScreen -->> NavigationSession: stopNavigation [method call]
    NavigationSession -->> NavigationScreen: stopTrip [method call]
    destroy NavigationScreen
    NavigationScreen ->> LandingScreen: [finish]
```

issue: dpad back on the NavigationScreen opens the LandingScreen, but doesn't stop the Navigation
