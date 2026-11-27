# Emergency Service Directory

A responsive single-page directory of Bangladesh's national emergency and helpline numbers, built with HTML, Tailwind CSS and vanilla JavaScript.

## Features

- Cards for 9 services: National Emergency (999), Police, Fire Service, Ambulance, Women & Child Helpline, Anti-Corruption, Electricity, BRAC and Bangladesh Railway
- **Copy** a number to the clipboard with one click, with a running copy counter
- **Call** a service: each call costs 20 coins from a starting balance of 100 and is logged with a timestamp in the call history
- **Clear history** button and a favourites (heart) counter
- Responsive layout for mobile, tablet and desktop

## Tech stack

HTML · Tailwind CSS · JavaScript (DOM manipulation, event handling, Clipboard API)

## Run it

Open `index.html` in any browser. No build step is needed.

## JavaScript concepts used

<details>
<summary>Answers to the assignment questions</summary>

**1. `getElementById` vs `getElementsByClassName` vs `querySelector` / `querySelectorAll`**
`getElementById` returns the one element with that ID. `getElementsByClassName` returns a live collection of all elements with that class. `querySelector` returns the first element matching a CSS selector, and `querySelectorAll` returns a static NodeList of all matches.

**2. Creating and inserting an element**
```js
const para = document.createElement("p");
para.textContent = "Hello World!";
document.body.appendChild(para);
```

**3. Event bubbling**
An event fired on an element travels up through its parent, grandparent and so on. Clicking a button inside a `div` triggers the button's handler first, then the `div`'s.

**4. Event delegation**
Instead of adding a listener to every child, add one listener to the parent and check `event.target`. It means less code, better performance, and it works for elements added later.

**5. `preventDefault()` vs `stopPropagation()`**
`preventDefault()` stops the browser's default action, such as submitting a form or following a link. `stopPropagation()` stops the event from bubbling up to parent elements.

</details>
