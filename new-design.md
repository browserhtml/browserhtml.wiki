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
// WIP
{
  "tabStrip": {
    "isActive": false
  },
  "runtimeUpdateAvailable": false,
  "input": {
    "value": "",
    "isFocused": false,
    "selection": {
      "start": 14,
      "end": 14,
      "direction": "forward"
    }
  },
  "rfa": {
    "id": -1
  },
  "webViewers": [
    {
      "isDark": false,
      "foregroundColor": null,
      "isPinned": true,
      "isConnecting": false,
      "isSelected": false,
      "meta": {},
      "input": null,
      "thumbnail": null,
      "uri": null,
      "canGoForward": false,
      "isFocused": false,
      "readyState": null,
      "isActive": false,
      "securityState": "insecure",
      "isLoading": false,
      "securityExtendedValidation": false,
      "zoom": 1,
      "backgroundColor": null,
      "location": null,
      "title": null,
      "icons": {},
      "id": "about:blank",
      "connectedAt": null,
      "canGoBack": false,
      "userInput": ""
    },
    {
      "isDark": false,
      "foregroundColor": null,
      "isConnecting": false,
      "isSelected": true,
      "meta": {},
      "startLoadingTime": 1298.251563,
      "input": null,
      "thumbnail": "blob:http://localhost:6060/d1be8c4f-ea91-a446-91d9-6ff6b304fb2f",
      "uri": "http://localhost:6060/src/about/settings/index.html",
      "canGoForward": false,
      "isFocused": false,
      "readyState": "loaded",
      "endLoadingTime": 1533.3274509999999,
      "isActive": true,
      "securityState": "insecure",
      "isLoading": false,
      "securityExtendedValidation": false,
      "zoom": 1,
      "backgroundColor": null,
      "location": "http://localhost:6060/src/about/settings/index.html",
      "contentOverflows": true,
      "title": "about:settings",
      "icons": {},
      "id": "c5886045-ef05-46b4-aa76-311c9c40df4c",
      "connectedAt": null,
      "canGoBack": false,
      "userInput": "http://localhost:6060/src/about/settings/index.html"
    },
    {
      "isDark": false,
      "foregroundColor": null,
      "isConnecting": false,
      "isSelected": false,
      "meta": {},
      "startLoadingTime": 1389.521854,
      "input": null,
      "thumbnail": "blob:http://localhost:6060/6a9a2ddb-73f3-ea40-9166-4eb86a357a52",
      "uri": "https://tw.campaign.bid.yahoo.com/activity?p=auc-1-0-150206-tky01&co_servername=ayex_et_aET150313u&co_servername2=aET0313",
      "progress": 1,
      "canGoForward": false,
      "isFocused": false,
      "readyState": "loaded",
      "endLoadingTime": 5537.253638,
      "isActive": false,
      "securityState": "secure",
      "isLoading": false,
      "securityExtendedValidation": false,
      "zoom": 1,
      "backgroundColor": null,
      "location": "https://tw.campaign.bid.yahoo.com/activity?p=auc-1-0-150206-tky01&co_servername=ayex_et_aET150313u&co_servername2=aET0313",
      "contentOverflows": true,
      "title": "Thank You感謝有你-Yahoo!奇摩拍賣",
      "icons": {},
      "id": "81c2f325-1538-4242-aeb9-68e38e49aaad",
      "connectedAt": null,
      "canGoBack": false,
      "userInput": "https://tw.campaign.bid.yahoo.com/activity?p=auc-1-0-150206-tky01&co_servername=ayex_et_aET150313u&co_servername2=aET0313"
    },
    {
      "isDark": false,
      "foregroundColor": null,
      "isConnecting": false,
      "isSelected": false,
      "meta": {},
      "startLoadingTime": 1257.281275,
      "input": null,
      "thumbnail": "blob:http://localhost:6060/68ddbe3a-f1b3-464e-b3b9-b0829f175668",
      "uri": "https://tw.yahoo.com/?p=us",
      "progress": 1,
      "canGoForward": false,
      "isFocused": false,
      "readyState": "loaded",
      "endLoadingTime": 5089.374718,
      "isActive": false,
      "securityState": "secure",
      "isLoading": false,
      "securityExtendedValidation": false,
      "zoom": 1,
      "backgroundColor": null,
      "location": "https://tw.yahoo.com/?p=us",
      "contentOverflows": true,
      "title": "Yahoo奇摩",
      "icons": {
        "https://s.yimg.com/rz/l/favicon.ico": {
          "href": "https://s.yimg.com/rz/l/favicon.ico",
          "rel": "shortcut icon",
          "msg_name": "iconchange"
        }
      },
      "id": "41571c7e-039a-4958-ad22-71ec769ff303",
      "connectedAt": null,
      "canGoBack": false,
      "userInput": "https://tw.yahoo.com/?p=us"
    },
    {
      "isDark": false,
      "foregroundColor": null,
      "isConnecting": false,
      "isSelected": false,
      "meta": {},
      "startLoadingTime": 1361.1992850000001,
      "input": null,
      "thumbnail": "blob:http://localhost:6060/c1da3271-5d10-8148-98fa-70c3d6f66844",
      "uri": "https://www.reddit.com/",
      "progress": 1,
      "canGoForward": false,
      "isFocused": false,
      "readyState": "loaded",
      "endLoadingTime": 7848.4329419999995,
      "isActive": false,
      "securityState": "secure",
      "isLoading": false,
      "securityExtendedValidation": false,
      "zoom": 1,
      "backgroundColor": null,
      "location": "https://www.reddit.com/",
      "contentOverflows": true,
      "title": "reddit: the front page of the internet",
      "icons": {
        "https://www.redditstatic.com/icon.png": {
          "href": "https://www.redditstatic.com/icon.png",
          "sizes": "256x256",
          "rel": "icon",
          "msg_name": "iconchange"
        },
        "https://www.redditstatic.com/favicon.ico": {
          "href": "https://www.redditstatic.com/favicon.ico",
          "rel": "shortcut icon",
          "msg_name": "iconchange"
        }
      },
      "id": "7e817c6e-b50a-4333-97c1-715bb7879ccc",
      "connectedAt": null,
      "canGoBack": false,
      "userInput": "https://www.reddit.com/"
    },
    {
      "isDark": false,
      "foregroundColor": null,
      "isConnecting": false,
      "isSelected": false,
      "meta": {},
      "startLoadingTime": 1403.5379990000001,
      "input": null,
      "thumbnail": "blob:http://localhost:6060/0fbaacee-afbb-7949-923a-832b5374c547",
      "uri": "http://qz.com/",
      "progress": 1,
      "canGoForward": false,
      "isFocused": false,
      "readyState": "loaded",
      "endLoadingTime": 6335.706014,
      "metadata": {
        "name": "application-name",
        "content": "Quartz",
        "lang": "en-US",
        "msg_name": "metachange"
      },
      "isActive": false,
      "securityState": "insecure",
      "isLoading": false,
      "securityExtendedValidation": false,
      "zoom": 1,
      "backgroundColor": null,
      "location": "http://qz.com/",
      "contentOverflows": true,
      "title": "Quartz",
      "icons": {
        "http://app.qz.com/img/icons/favicon.ico": {
          "href": "http://app.qz.com/img/icons/favicon.ico",
          "rel": "shortcut icon",
          "msg_name": "iconchange"
        }
      },
      "id": "0db06e68-d34e-4ea2-b6a7-e2a3f4fb2532",
      "connectedAt": null,
      "canGoBack": false,
      "userInput": "http://qz.com/"
    }
  ],
  "suggestions": {
    "selectedIndex": -1,
    "list": []
  },
  "isDocumentFocused": false,
  "dashboard": {
    "navigation": {
      "backgroundColor": "#437",
      "foregroundColor": "#fff",
      "isDark": true
    },
    "wallpaper": {
      "backgroundColor": "#437",
      "foregroundColor": "rgb(255,255,255)",
      "posterImage": "wallpaper/dock.jpg"
    },
    "items": [
      {
        "image": "tiles/facebook.com.png",
        "uri": "https://facebook.com",
        "title": "facebook.com"
      },
      {
        "image": "tiles/youtube.com.png",
        "uri": "https://youtube.com",
        "title": "youtube.com"
      },
      {
        "image": "tiles/amazon.com.png",
        "uri": "https://amazon.com",
        "title": "amazon.com"
      },
      {
        "image": "tiles/wikipedia.org.png",
        "uri": "https://wikipedia.org",
        "title": "wikipedia.org"
      },
      {
        "image": "tiles/twitter.com.png",
        "uri": "https://twitter.com",
        "title": "twitter.com"
      },
      {
        "image": "tiles/mail.google.com.png",
        "uri": "https://mail.google.com",
        "title": "mail.google.com"
      },
      {
        "image": "tiles/nytimes.com.png",
        "uri": "https://nytimes.com",
        "title": "nytimes.com"
      },
      {
        "image": "tiles/qz.com.png",
        "uri": "http://qz.com",
        "title": "qz.com"
      },
      {
        "image": "tiles/github.com.png",
        "uri": "https://github.com",
        "title": "github.com"
      },
      {
        "image": "tiles/dropbox.com.png",
        "uri": "https://dropbox.com",
        "title": "dropbox.com"
      },
      {
        "image": "tiles/linkedin.com.png",
        "uri": "https://linkedin.com",
        "title": "linkedin.com"
      },
      {
        "image": "tiles/yahoo.com.png",
        "uri": "https://yahoo.com",
        "title": "yahoo.com"
      }
    ]
  },
  "appUpdateAvailable": false
}
```