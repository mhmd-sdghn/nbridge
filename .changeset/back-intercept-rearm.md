---
"nbridge": patch
---

`useBackIntercept` and `BackInterceptManager.register` take a new `{ rearm: false }` option for intercepts that close a dialog or a sheet. A back press then turns the intercept off and fires the callback without pushing a history entry from inside the back event. On Android, that push made the WebView treat the page's history as skippable, so the next back press closed the WebView instead of going to the previous page. The default behaviour is unchanged.
