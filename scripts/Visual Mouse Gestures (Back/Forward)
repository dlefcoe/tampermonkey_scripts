// ==UserScript==
// @name         Visual Mouse Gestures (Back/Forward)
// @namespace    http://tampermonkey.net/
// @version      1.2
// @description  Right-click + Swipe: Green/Red arrows for navigation with Stop Sign logic.
// @author       Gemini
// @match        *://*/*
// @icon         https://cdn-icons-png.flaticon.com/128/1969/1969142.png
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    let startX = 0;
    let isRightClick = false;
    const threshold = 80; // Pixels to move before triggering

    // Create the visual HUD element
    const indicator = document.createElement('div');
    Object.assign(indicator.style, {
        position: 'fixed',
        top: '50%',
        left: '50%',
        transform: 'translate(-50%, -50%)',
        fontSize: '100px',
        zIndex: '100000',
        pointerEvents: 'none',
        display: 'none',
        fontFamily: 'Arial, sans-serif',
        textShadow: '0px 4px 10px rgba(0,0,0,0.3)',
        transition: 'opacity 0.1s ease-in-out'
    });
    document.body.appendChild(indicator);

    window.addEventListener('mousedown', (e) => {
        if (e.button === 2) { // Right click
            startX = e.clientX;
            isRightClick = true;
        }
    });

    window.addEventListener('mousemove', (e) => {
        if (!isRightClick) return;

        const diffX = e.clientX - startX;

        if (diffX < -threshold) {
            // Swipe Left = Back
            const canGoBack = window.history.length > 1;
            indicator.innerText = canGoBack ? '⬅️' : '🚫';
            indicator.style.color = canGoBack ? '#ff4d4d' : '#ffffff';
            indicator.style.display = 'block';
        }
        else if (diffX > threshold) {
            // Swipe Right = Forward
            // Browser security prevents knowing if forward history exists,
            // so we show the green arrow as the intended action.
            indicator.innerText = '➡️';
            indicator.style.color = '#2ecc71';
            indicator.style.display = 'block';
        }
        else {
            indicator.style.display = 'none';
        }
    });

    window.addEventListener('mouseup', (e) => {
        if (e.button === 2 && isRightClick) {
            const diffX = e.clientX - startX;

            if (Math.abs(diffX) > threshold) {
                if (diffX < 0) {
                    window.history.back();
                } else {
                    window.history.forward();
                }

                // Block the context menu only if a gesture happened
                const preventMenu = (event) => {
                    event.preventDefault();
                    window.removeEventListener('contextmenu', preventMenu);
                };
                window.addEventListener('contextmenu', preventMenu);
            }

            isRightClick = false;
            indicator.style.display = 'none';
        }
    });
})();
