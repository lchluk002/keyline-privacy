# Keyline privacy

This statement covers Keyline version 1.4.0.

Keyline reads the titles and addresses of open tabs and web bookmarks, bookmark folder names, and tab state such as the active window, recency, pinning, and muting. It uses this information to rank suggestions and carry out the browser actions you select.

When you type an All query in a regular window, Keyline searches Chrome’s browsing history locally. It uses matching web page titles, addresses and last visit times to suggest pages to reopen. History suggestions use Chrome’s cached icons. Incognito palettes skip history searches.

Keyline first requests icons from Chrome’s local cache. On a miss it can load the image URL supplied by an open tab from the same origin. The website or its icon host may receive an ordinary image request with your IP address. Keyline suppresses the referrer. If you enable missing website icons, Keyline may also request `/favicon.ico` from the origin of a displayed bookmark. That preference is saved locally. Icon requests do not include your search text, and Keyline uses no central favicon service.

On ordinary websites the palette opens in an extension-origin frame when you invoke it. That frame contains the search field and results. On protected pages the palette opens in its own window.

The search index and text you type are processed locally in Chrome and held in memory. Keyline has no account, developer-operated server, analytics, advertising, or persistent query history.

Keyline writes the selected URL to the clipboard only when you use its copy command. The explicit web search preference is stored locally. When enabled, a Google search requires ⌘Return or Ctrl+Enter.

When you choose a Google search or use its keyboard shortcut, Chrome opens Google with the search text in the URL. When you open a web address, bookmark or history result, Chrome navigates to that destination. Those services receive ordinary browser requests under their own privacy practices. Chrome’s own browsing history, sync, bookmark storage, and other browser settings continue to apply.

## Chrome Web Store Limited Use

Keyline’s use of information from Chrome APIs complies with the Chrome Web Store User Data Policy, including its Limited Use requirements.
