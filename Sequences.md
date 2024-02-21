```mermaid
sequenceDiagram
    LandingScreen ->> SearchScreen: search action
    SearchScreen ->> RoutePreviewScreen: search result choosen
    RoutePreviewScreen ->> NavigationScreen: start
    NavigationScreen ->> LandingScreen: stop action
```