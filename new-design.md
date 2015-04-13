# Components hierarchy:

```
- Main
  - WindowBar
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
- **WindowBar**: the header of the browser. Doesn't overlap with content. Use 2 snap-points (`top:0` & `bottom:0`);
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

```js
{

  isDocumentFocused: false,

  updates: {
    app: true,
    runtime: true
  },

  locationBar: {
    value: "foo",
    isFocused: true,
    selection: {
      start: 14, // Int
      end: 14, // Int
      direction: "forward"
    }
  },

  suggestions: {
    selected: 42, // Int
    entries: [{type: "history",
               href: "http://google.com",
               text: "google"}]
  },

  webviews: [{

    // No readyState.

    id: "0db06e68-d34e-4ea2-b6a7-e2a3f4fb2532",

    canGoForward: false,
    canGoBack: false,

    // Not sure about that. Will need to be reset immediatly.
    goBack: true,
    goForward: false,

    isFocused: false,
    isSelected: false,

    isPreviewSelected: false,
    thumbnail: "blob:http://localhost:6060/c1da3271-5d10-8148-98fa-70c3d6f66844",

    isLoading: false,
    progress: 0.81 // float between 0 and 1

    startLoadingTime: 1361.19,  // -1 by default
    connectedTime: 5432.42,     // -1 if not connected
    endLoadingTime: 7848.43,    // -1 if not loaded

    userinput: "foo",
    url: "https://www.reddit.com/",
    title: "reddit: the front page of the internet",

    securityState: SECURITY_STATE_*, // can be SECURITY_STATE_BROKEN, SECURITY_STATE_SECURE or SECURITY_STATE_UNSECURE.
    securityExtendedValidation: false,

    zoom: 1, // float
    contentOverflows: true,

    isPrivileged: false,       // about:* pages
    contentBelowWindowBar: false, // For dashboard or any webview that needs to be below the WindowBar
  }],

}
```