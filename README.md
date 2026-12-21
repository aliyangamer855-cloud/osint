# osint
These are small scripts for open-source intelligence tasks.

Includes:
* A [Chrome extension](https://github.com/eenblam/osint/tree/main/tiktok/extension) for extracting metadata from TikTok video pages
    * A Javascript [bookmarklet](https://github.com/eenblam/osint/blob/main/tiktok/bookmarklet.js) for doing the same in Firefox
* A [bookmarklet](https://github.com/eenblam/osint/blob/main/yandexify.js) to enable clicking an image on the page to open it in Yandex's reverse image search
javascript:(function() {
  const allTimeElements = document.querySelectorAll('time');
  let matchingEl = null;

  allTimeElements.forEach((timeElement) => {
    if (timeElement.hasAttribute('datetime')) {
      matchingEl = timeElement;
    }
  });

  if (matchingEl) {
    const dateTime = new Date(matchingEl.getAttribute('datetime'));
    const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric', hour: 'numeric', minute: 'numeric', second: 'numeric', timeZoneName: 'short' };
    const naturalLanguageDateTime = dateTime.toLocaleDateString(undefined, options);
    const tempInput = document.createElement('textarea');
    tempInput.value = `${naturalLanguageDateTime} \n${window.location.href}`;
    document.body.appendChild(tempInput);
    tempInput.select();
    document.execCommand('copy');
    document.body.removeChild(tempInput);
    alert(`Date and Time: ${naturalLanguageDateTime}\n\nURL: ${window.location.href}\n\nCopied to clipboard!`);
  } else {
    alert('Could not find matching HTML code.');
  }
})();https://www.instagram.com/notyourss887?lqvp=ODNoajUwdjk1NmZp
