```mermaid
sequenceDiagram
    LandingScreen ->> SearchScreen: search action
    SearchScreen ->> RoutePreviewScreen: search result choosen
    RoutePreviewScreen ->> NavigationScreen: start
    NavigationScreen ->> LandingScreen: stop action
```

issue: dpad back on the NavigationScreen opens the LandingScreen, but doesn't stop the Navigation