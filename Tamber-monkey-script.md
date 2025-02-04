Welcome to the tdv-tampermonkey-script wiki!

`// ==UserScript==
// @name         TradingView Random Replay & Auto Scale Buttons
// @namespace    http://tampermonkey.net/
// @version      1.0
// @description  Adds two buttons at the bottom center: "Random Replay" triggers Bar Replay workflow (with calendar update and auto scale) and "A" immediately clicks the "Auto (fits data to screen)" button.
// @match        *://*.tradingview.com/*
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    // --- Utility: Wait until an element matching the selector exists, then call the callback.
    function waitForElement(selector, callback, interval = 300, timeout = 15000) {
        const startTime = Date.now();
        (function check() {
            const element = document.querySelector(selector);
            if (element) {
                console.log("Found element for selector:", selector);
                callback(element);
            } else if (Date.now() - startTime < timeout) {
                setTimeout(check, interval);
            } else {
                console.warn("Timeout waiting for", selector);
            }
        })();
    }

    // --- Utility: Force-set an input field's value using the native property setter.
    function setInputValue(input, value) {
        console.log("Setting input value to:", value);
        input.value = "";  // clear the input
        const nativeSetter = Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value').set;
        nativeSetter.call(input, value);
        input.dispatchEvent(new Event('input', { bubbles: true }));
        input.dispatchEvent(new Event('change', { bubbles: true }));
    }

    // --- Utility: Generate a random date within the last 10 years with time fixed to 09:30.
    function getRandomDateWithinLast10YearsAt0930() {
        const now = new Date();
        const tenYearsAgo = new Date(now.getFullYear() - 10, now.getMonth(), now.getDate());
        const randomTime = tenYearsAgo.getTime() + Math.random() * (now.getTime() - tenYearsAgo.getTime());
        const randomDate = new Date(randomTime);
        randomDate.setHours(9, 30, 0, 0);
        return randomDate;
    }

    // --- Utility: Format a date as "YYYY-MM-DD HH:mm".
    function formatDate(date) {
        const yyyy = date.getFullYear();
        const mm = ("0" + (date.getMonth() + 1)).slice(-2);
        const dd = ("0" + date.getDate()).slice(-2);
        const hh = ("0" + date.getHours()).slice(-2);
        const min = ("0" + date.getMinutes()).slice(-2);
        return `${yyyy}-${mm}-${dd} ${hh}:${min}`;
    }

    // --- Function: Click the Auto Scale button.
    function clickAutoScale() {
        const autoScaleButton = document.querySelector('button[data-tooltip="Auto (fits data to screen)"]');
        if (autoScaleButton) {
            console.log("Clicking 'Auto (fits data to screen)' button.");
            autoScaleButton.click();
        } else {
            console.warn("'Auto (fits data to screen)' button not found.");
        }
    }

    // --- Main workflow: Random Replay button click handler.
    function onRandomReplayClick() {
        // Step 4: Generate a random date with time fixed to 09:30.
        const randomDate = getRandomDateWithinLast10YearsAt0930();
        const formattedDateTime = formatDate(randomDate); // e.g., "YYYY-MM-DD 09:30"
        const [datePart, timePart] = formattedDateTime.split(" ");
        console.log("Random date generated:", formattedDateTime);

        // Step 1: Activate Bar Replay mode by clicking the Bar Replay button.
        const barReplayButton = document.getElementById("header-toolbar-replay");
        if (!barReplayButton) {
            alert("Bar Replay button not found.");
            return;
        }
        if (barReplayButton.getAttribute("aria-pressed") === "false") {
            barReplayButton.click();
            console.log("Activated Bar Replay mode.");
        } else {
            console.log("Bar Replay mode already active.");
        }

        // Step 2: Click the Bar Replay “Select date” control.
        waitForElement('div.selectDateBar__button-rEmcWy54', (selectDateControl) => {
            console.log("Clicking 'Select date' control.");
            selectDateControl.click();

            // Step 3: Wait briefly, then wait for the calendar dialog to open.
            setTimeout(() => {
                waitForElement('div[data-name="select-date-dialog"]', (dialog) => {
                    console.log("Calendar dialog opened.");
                    // Extra delay to ensure the dialog is fully rendered.
                    setTimeout(() => {
                        // Step 5: Force‑set the date input.
                        const dateInput = dialog.querySelector('.date-PNiXwSz6 input');
                        if (!dateInput) {
                            alert("Date input field not found in calendar dialog.");
                            return;
                        }
                        dateInput.focus();
                        setInputValue(dateInput, datePart);
                        console.log("Set calendar date to:", datePart);

                        // Force‑set the time input.
                        const timeInput = dialog.querySelector('input[role="combobox"]');
                        if (!timeInput) {
                            alert("Time input field not found in calendar dialog.");
                            return;
                        }
                        timeInput.focus();
                        setInputValue(timeInput, timePart);
                        console.log("Set calendar time to:", timePart);

                        // Step 6: Click the confirmation ("Select") button.
                        setTimeout(() => {
                            const confirmButton = dialog.querySelector('button[data-name="submit-button"]');
                            if (!confirmButton) {
                                alert("Confirmation button not found in calendar dialog.");
                                return;
                            }
                            console.log("Clicking confirmation button.");
                            confirmButton.click();

                            // Final Step: After a short delay, click the Auto Scale button.
                            setTimeout(() => {
                                clickAutoScale();
                            }, 1000);
                        }, 500);
                    }, 1000);
                });
            }, 1000);
        });
    }

    // --- Create a container for our buttons at the bottom center.
    function createButtonContainer() {
        const container = document.createElement('div');
        Object.assign(container.style, {
            position: 'fixed',
            left: '50%',
            bottom: '20px',
            transform: 'translateX(-50%)',
            zIndex: 9999,
            display: 'flex',
            gap: '10px',
            alignItems: 'center'
        });
        document.body.appendChild(container);
        return container;
    }

    // --- Create and insert the custom buttons.
    function createCustomButtons() {
        const container = createButtonContainer();

        // Random Replay Button (larger)
        const randomReplayButton = document.createElement('button');
        randomReplayButton.textContent = "Random Replay";
        Object.assign(randomReplayButton.style, {
            padding: '12px 20px',
            fontSize: '16px',
            backgroundColor: '#2c3e50',
            color: '#ecf0f1',
            border: 'none',
            borderRadius: '5px',
            cursor: 'pointer',
            boxShadow: '0px 2px 10px rgba(0,0,0,0.3)'
        });
        randomReplayButton.addEventListener('click', onRandomReplayClick);
        container.appendChild(randomReplayButton);

        // Auto Scale Button ("A")
        const autoButton = document.createElement('button');
        autoButton.textContent = "A";
        Object.assign(autoButton.style, {
            padding: '8px 12px',
            fontSize: '14px',
            backgroundColor: '#3498db',
            color: '#fff',
            border: 'none',
            borderRadius: '3px',
            cursor: 'pointer',
            boxShadow: '0px 2px 6px rgba(0,0,0,0.3)'
        });
        autoButton.addEventListener('click', clickAutoScale);
        container.appendChild(autoButton);
    }

    // --- Wait until document.body is ready, then create our buttons.
    function waitForBody() {
        if (document.body) {
            createCustomButtons();
        } else {
            setTimeout(waitForBody, 500);
        }
    }
    waitForBody();

})();`




