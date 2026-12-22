# Keyline privacy

This statement covers Keyline version 1.8.0.

Keyline reads the titles and addresses of open tabs and web bookmarks, bookmark folder names, and tab state such as the active window, recency, pinning, and muting. If you allow tab groups, it also reads their names. It uses this information to rank suggestions, display recently used tabs in the tab switcher, and carry out the browser actions you select.

When you type in All or History in a regular window, Keyline searches Chrome’s browsing history locally. It uses matching web page titles, addresses and last visit times to suggest pages to reopen. It uses Chrome’s visit counts to order them. History suggestions use Chrome’s cached icons. Incognito palettes skip history searches.

Keyline first requests icons from Chrome’s local cache. On a miss it can load the image URL supplied by an open tab from the same origin. The website or its icon host may receive an ordinary image request with your IP address. Keyline suppresses the referrer. If you enable missing website icons, Keyline may also request `/favicon.ico` from the origin of a displayed bookmark. That preference is saved locally. Icon requests do not include your search text, and Keyline uses no central favicon service.

On ordinary websites the palette opens in an extension-origin frame when you invoke it. That frame contains the search field and results. On protected pages the palette opens in its own window.

Google suggestions are off by default. If you turn them on in settings, Chrome asks you to allow access to `suggestqueries.google.com`. Keyline then sends the text you type in All to Google while you type, without cookies, and lists the searches Google suggests. Google also receives your IP address. Keyline does not send addresses, keyword queries, text longer than 100 characters, or anything typed in the other filters or in incognito windows. Suggestions stop when you turn them off or require a shortcut for web searches.

Otherwise, the search index and text you type are processed locally in Chrome and held in memory. Keyline has no account, developer-operated server, analytics, advertising, or persistent query history.

Keyline writes the selected URL to the clipboard only when you use its copy command. Your preferences and keywords are stored locally. When explicit web search is enabled, a web search requires ⌘Return or Ctrl+Enter.

When you choose a web search or use its keyboard shortcut, Chrome sends the search text to your default search engine. When you open a web address, keyword, bookmark or history result, Chrome navigates to that destination. Those services receive ordinary browser requests under their own privacy practices. Chrome’s own browsing history, sync, bookmark storage, and other browser settings continue to apply.

## Chrome Web Store Limited Use

Keyline’s use of information from Chrome APIs complies with the Chrome Web Store User Data Policy, including its Limited Use requirements.
