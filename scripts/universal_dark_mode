// ==UserScript==
// @name         Universal Dark Mode
// @namespace    http://tampermonkey.net/
// @version      1.1
// @description  Applies a dark theme to most websites using CSS filters.
// @author       Assistant
// @match        *://*/*
// @icon         https://cdn-icons-png.flaticon.com/128/5265/5265061.png
// @grant        none
// @run-at       document-start
// ==/UserScript==

(function() {
    'use strict';

    // CSS filter approach: Inverts colors and corrects hue
    const css = `
        html {
            filter: invert(1) hue-rotate(180deg) !important;
        }

        /* Re-invert media so images and videos look normal */
        img, video, iframe, canvas, [style*="background-image"] {
            filter: invert(1) hue-rotate(180deg) !important;
        }
    `;

    const style = document.createElement('style');
    style.type = 'text/css';
    style.appendChild(document.createTextNode(css));

    // Inject immediately to mitigate white background flashes
    if (document.documentElement) {
        document.documentElement.appendChild(style);
    } else {
        const observer = new MutationObserver(() => {
            if (document.documentElement) {
                document.documentElement.appendChild(style);
                observer.disconnect();
            }
        });
        observer.observe(document, {childList: true, subtree: true});
    }
})();

