current:
```mermaid
flowchart TD
    LandingScreen[LandingScreen] <-->|intent with coordinates / back| RoutePreviewScreen
    LandingScreen <-->|intent with query / back| SearchResultScreen
    LandingScreen <-->|search action / back| SearchScreen

    SearchResultScreen <-->|search result choosen / back| RoutePreviewScreen
    SearchScreen <-->|search result choosen / back| RoutePreviewScreen

    RoutePreviewScreen -->|route choosen| NavigationScreen

    NavigationScreen -->|stop| LandingScreen
```
current with unified Landing/NavigationScreen:
```mermaid
flowchart TD
    LandingScreen[Landing/NavigationScreen] <-->|intent with coordinates / back| RoutePreviewScreen
    LandingScreen <-->|intent with query / back| SearchResultScreen
    LandingScreen <-->|search action / back| SearchScreen

    SearchResultScreen <-->|search result choosen / back| RoutePreviewScreen
    SearchScreen <-->|search result choosen / back| RoutePreviewScreen

    RoutePreviewScreen -->|route choosen / pop to root| LandingScreen

    LandingScreen -->|stop| LandingScreen
```

current + add to existing route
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

```mermaid
flowchart TD
    LandingScreen[Landing/Navigation-Screen] -->|intent with coordinates| RouteExistsDecision{route exists?}
    LandingScreen -->|intent with query| SearchResultScreen
    SearchResultScreen -->|search result choosen| RouteExistsDecision

    RouteExistsDecision -->|yes| ExistingRouteDialogScreen
    RouteExistsDecision -->|no| RoutePreviewScreen

    LandingScreen -->|search action| SearchScreen
    SearchScreen -->|search result choosen| RouteExistsDecision

    ExistingRouteDialogScreen -->|add choosen| AddToRouteScreen
    ExistingRouteDialogScreen -->|replace choosen| RoutePreviewScreen

    AddToRouteScreen -->|insert after choosen| RoutePreviewScreen

    RoutePreviewScreen -->|route choosen| LandingScreen
```
