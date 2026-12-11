---
layout: default
title: Privacy Policy - Bookpage Chrome extension
---

# Privacy Policy — Bookpage Landing

**Effective date:** November 23, 2026
**Applies to:** the Bookpage CChrome extension (version 1.0.0 and later)

Bookpage exstention turns your Chrome bookmarks into a landing page that opens on every new tab. This policy explains what data the extension reads, where it is stored, and what leaves your browser.

**Short version:** Bookpage does not collect, sell, or transmit your bookmarks, browsing history, or personal information to the developer or to any analytics service. It has no accounts, no analytics, and no advertising. The only outside request it can make is for an optional background photo, which is off by default.

---

## 1. Data the extension accesses

### Bookmarks (read-only)
The extension reads your bookmark tree through Chrome's `bookmarks` API so it can display your folders and links on the page. It only reads bookmarks; it never creates, edits, moves, or deletes them. Bookmark data is used to render the page inside your browser and is not sent anywhere.

### Settings and preferences
Your choices in the Customize panel (theme colors, column layout, which folders are shown, utility links, widget toggles, your display name, and background settings) are saved with Chrome's `storage` API under `chrome.storage.sync`. Chrome syncs this data across your signed-in Chrome profiles using your Google account, under Google's own privacy terms. The developer has no access to this data.

### Favicons
Site icons are fetched through Chrome's built-in favicon service (the `favicon` permission). No icon requests are sent to the developer or to third parties. Links without an icon show a colored letter tile instead.

### What is not accessed
Bookpage does not read your browsing history, page content, cookies, passwords, form data, or the contents of any website you visit. It does not request access to any website's data (it requests no host permissions).

---

## 2. Network requests

Bookpage makes no network requests in its default configuration. The exceptions are:

- **Background photo (optional, off by default).** If you turn on a background photo, the extension loads an image from `images.unsplash.com`, the image host for [Unsplash](https://unsplash.com). Loading the image sends your IP address and the requested photo's identifier to Unsplash, as with any image on the web. Unsplash handles that data under its own privacy policy. If you paste a custom image URL instead, your browser loads that image from the host you enter. You can turn the background photo off at any time in Customize.
- **Search (only when you use it).** Pressing Enter in the search box with no matching bookmark opens a Google search for your query in a browser tab. This is a normal page navigation, and Google handles it under its own privacy policy. Your search text is not sent by the extension itself.
- **Links you click.** Opening a bookmark or utility link navigates to that site in your browser, as normal browsing.

The extension does not include analytics, crash reporting, advertising SDKs, remote code, or any developer-operated server.

---

## 3. Data we do not collect, sell, or share

The developer does not collect, store on any server, sell, rent, or share:

- your bookmarks or their titles and URLs,
- your settings or display name,
- your browsing activity,
- your IP address (other than the Unsplash photo request described above, which goes to Unsplash, not to the developer),
- any personally identifiable information.

Bookpage is not used for personalized advertising and does not use or transfer data for purposes unrelated to its single purpose of displaying your bookmarks as a landing page.

---

## 4. Storage and retention

- Settings are stored in Chrome's extension storage on your device and synced by Chrome as described in Section 1.
- Bookmarks are read from Chrome's bookmark store and are not copied to any other location.
- To remove all data the extension has saved, uninstall the extension. Chrome deletes its extension storage at that point.

---

## 5. Children's privacy

Bookpage is not directed at children under 13 and does not knowingly collect personal information from anyone.

---

## 6. Changes to this policy

If the extension's data practices change, this policy will be updated, the effective date will be revised, and a notice will be included in the extension's release notes. Material changes that expand data collection will be announced before they take effect.

---

## 7. Contact

Questions about this policy can be sent to:

**Cortney Robinson**

**[&#x68;&#101;&#x6c;&#108;&#x6f;&#64;&#x63;&#111;&#x72;&#116;&#x6e;&#101;&#x79;&#114;&#x6f;&#98;&#x69;&#110;&#x73;&#111;&#x6e;&#46;&#x63;&#111;&#x6d;](mailto:&#109;&#x61;&#105;&#x6c;&#116;&#x6f;&#58;&#x68;&#101;&#x6c;&#108;&#x6f;&#64;&#x63;&#111;&#x72;&#116;&#x6e;&#101;&#x79;&#114;&#x6f;&#98;&#x69;&#110;&#x73;&#111;&#x6e;&#46;&#x63;&#111;&#x6d;)**

---

## 8. Compliance with Chrome Web Store policies

This extension uses the bookmarks permission only to display the user's bookmarks to the user. It does not transfer, sell, or use this data for advertising, creditworthiness, or any purpose unrelated to the extension's single purpose, and it does not allow humans to read the data except as needed for security or with the user's consent.
