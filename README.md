# number-test-cheat

code:

(() => {
  if (window.__numberMemoryBotInterval) {
    clearInterval(window.__numberMemoryBotInterval);
    console.log("old bot stopped");
  }

  let savedNumber = "";
  let filledNumber = "";
  let lastClickTime = 0;

  function setInputValue(input, value) {
    const setter = Object.getOwnPropertyDescriptor(
      HTMLInputElement.prototype,
      "value"
    ).set;

    setter.call(input, value);

    input.dispatchEvent(new Event("input", { bubbles: true }));
    input.dispatchEvent(new Event("change", { bubbles: true }));
    input.dispatchEvent(new KeyboardEvent("keyup", { bubbles: true }));
  }

  function click(el) {
    if (!el) return false;

    const now = Date.now();
    if (now - lastClickTime < 300) return false;
    lastClickTime = now;

    el.dispatchEvent(new MouseEvent("mousedown", { bubbles: true }));
    el.dispatchEvent(new MouseEvent("mouseup", { bubbles: true }));
    el.click();

    console.log("clicked:", el.textContent.trim());
    return true;
  }

  function findClickableByText(words) {
    const elements = [
      ...document.querySelectorAll(
        "button, .button, .call-to-action, [role='button'], input[type='submit']"
      )
    ];

    return elements.find(el => {
      const text = (
        el.textContent ||
        el.value ||
        ""
      ).trim().toLowerCase();

      return words.some(w => text.includes(w));
    });
  }

  window.__numberMemoryBotInterval = setInterval(() => {
    const numberEl = document.querySelector(".big-number");
    const inputEl =
      document.querySelector('input[ng-model="userAnswer"]') ||
      document.querySelector("input");

    if (numberEl) {
      const num = numberEl.textContent.trim();

      if (num && num !== savedNumber) {
        savedNumber = num;
        filledNumber = "";
        console.log("saved number:", savedNumber);
      }
    }

    if (inputEl && savedNumber && filledNumber !== savedNumber) {
      setInputValue(inputEl, savedNumber);
      filledNumber = savedNumber;
      console.log("auto put:", savedNumber);

      setTimeout(() => {
        click(findClickableByText(["submit"]));
      }, 120);

      return;
    }

    const nextBtn = findClickableByText(["next", "continue"]);
    if (nextBtn && !inputEl) {
      click(nextBtn);
    }
  }, 100);

  console.log("number memory auto-put + submit + next bot running");
})();
