Components hierarchy:

* a
* * b
* * * c


```
- Main
  - Navbar
    - WindowControls
    - LocationBar
       - buttons & input
    - ProgressBar
  - PreviewBox
    - [Preview]
  - SuggestionsBox
    - [Suggestion]
  - Deck
    - WebView
      - iframe src=dashboard.html
    - WebView
      - iframe
    - WebView
      - iframe
    - ...
  - BannerBox     // container for banners, like "update available"
     - [banner]
  - Veil
```