```mermaid
flowchart TD
    LandingScreen[LandingScreen] -->|intent with coordinates| RoutePreviewScreen
    LandingScreen -->|intent with query| SearchResultScreen
    SearchResultScreen -->|search result choosen| RouteExistsDecision{route exists?}

    RouteExistsDecision -->|yes| ExistingRouteDialogScreen
    RouteExistsDecision -->|no| RoutePreviewScreen

    RoutePreviewScreen -->|route choosen| NavigationScreen

    LandingScreen -->|search action| SearchScreen
    SearchScreen -->|search result choosen| RoutePreviewScreen

    NavigationScreen -->|intent with coordinates| ExistingRouteDialogScreen
    NavigationScreen -->|intent with query| SearchResultScreen

    ExistingRouteDialogScreen -->|add choosen| AddToRouteScreen
    ExistingRouteDialogScreen -->|replace choosen| RoutePreviewScreen

    AddToRouteScreen -->|insert after choosen| RoutePreviewScreen
```

