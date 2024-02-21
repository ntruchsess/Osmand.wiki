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

full mermaid diagram source with creation/removal of participants (not supported by github yet):
```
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
    SearchScreen ->> NavigationScreen: [push by NavigationSession.startNavigation]
    destroy SearchScreen
    SearchScreen ->> LandingScreen: [finish]
    NavigationScreen ->> NavigationScreen: stop action
    NavigationScreen -->> NavigationSession: stopNavigation [method call]
    NavigationSession -->> NavigationScreen: stopTrip [method call]
    destroy NavigationScreen
    NavigationScreen ->> NavigationScreen: [finish]
```