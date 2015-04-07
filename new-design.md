# Components hierarchy:

```
- Main
  - TopBar
    - WindowControls
    - LocationBar
       - buttons & input
    - ProgressBar
  - PreviewBox
    - [Preview]
  - SuggestionBox
    - [Suggestion]
  - WebViewBox
    - WebView
      - iframe src=dashboard.html
    - WebView
      - iframe
    - WebView
      - iframe
    - ...
  - BannerBox
     - [banner]
  - Veil
```

- **Main**: top level container. Could be `<body>`, but I'm not sure we can rewrite `<body>` as a React component. Height: `100vh`. Its content will overflow. It uses `scrollgrab=true` to scroll first;
- **TopBar**: the header of the browser. Doesn't overlap with content. Use 2 snap-points (`top:0` & `bottom:0`);
- **WindowControls**: Maximize, minimize and close buttons. style and position depend on the OS;
- **LocationBar**: Where the url and title of the page are displayed. It's editable;
- **ProgressBar**: show the loading progress of a page;
- **PreviewBox**: Contains several **Preview**. Aka "tabstrip". Covers content. Doesn't cover navbar;
- **Preview**: show a preview of a **WebView** (can include screenshot, favicon, page title, close button, ...);
- **SuggestionBox**: Contains several **Suggestion**;  Covers content. Doesn't cover navbar;
- **Suggestion**: a URL or search suggestion. Equivalent of Awesomebar panel item in Firefox;
- **WebViewBox**: A deck of **WebView**. Height is 100vh, forcing the **Main** to be scrollable by the height of the **Navbar**. Note: First **WebView** is *dashboard.html*, which is positioned in a way that it's displayed below the **Navbar**;
- **WebView**: actual page. It's a mozbrowser iframe wrapper;
- **BannerBox**: Contains several **Banner**;
- **Banner**: Message for the user. For example: "Update available. Click";
- **Veil**: A dark veil covering the **WebViewBox**.

# State:

```json


```