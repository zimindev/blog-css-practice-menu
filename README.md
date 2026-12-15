# CSS Practice: A Responsive Menu Without JavaScript 🍔

![CSS Practice: A Responsive Menu Without JavaScript](cover.png)

> Build a responsive burger menu with HTML and CSS only: a hidden checkbox, :has(), a media query and keyboard access.

📖 Read on the blog: [blog.zimin.dev/css-practice-responsive-menu-without-javascript](https://blog.zimin.dev/css-practice-responsive-menu-without-javascript/)

▶️ Live demo: [zimindev.github.io/blog-css-practice-menu](https://zimindev.github.io/blog-css-practice-menu/)

Hi, friends! Let's build a menu that is a row of links on a computer and hides behind a button on a phone. No JavaScript at all.

## HTML

A checkbox remembers the state: open or closed. The label works as the button.

```html
<header class="header">
  <a class="logo" href="#">MySite</a>

  <label class="burger">
    <input type="checkbox" class="burger__input" aria-label="Show menu">
    <span class="burger__icon"></span>
  </label>

  <nav class="nav" aria-label="Main">
    <a href="#">Home</a>
    <a href="#">Blog</a>
    <a href="#">Contact</a>
  </nav>
</header>
```

## The wide-screen version

```css
.header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
  background: #161b22;
  border-radius: 14px;
}

.logo { font-weight: 700; font-size: 1.3rem; }

.header a { color: #fff; text-decoration: none; }

.nav { display: flex; gap: 24px; }
.nav a:hover { color: #79c0ff; }

.burger { display: none; }
```

## The button

Three lines are one element and two shadows. The checkbox is invisible but stays on the page, so it can be reached with the Tab key.

```css
.burger {
  position: relative;
  width: 44px;
  height: 44px;
  cursor: pointer;
}

.burger__input {
  position: absolute;
  inset: 0;
  margin: 0;
  opacity: 0;
  cursor: pointer;
}

.burger__icon {
  position: absolute;
  top: 21px;
  left: 8px;
  width: 28px;
  height: 3px;
  background: #fff;
  box-shadow: 0 -9px #fff, 0 9px #fff;
  pointer-events: none;
}

.burger__input:focus-visible + .burger__icon {
  outline: 2px solid #79c0ff;
  outline-offset: 14px;
}
```

## The mobile version

```css
@media (max-width: 640px) {
  .burger { display: block; }

  .nav {
    display: none;
    flex-direction: column;
    width: 100%;
    padding-top: 16px;
  }

  .header:has(.burger__input:checked) .nav { display: flex; }
}
```

`:has()` checks whether there is a ticked checkbox inside the header, and shows the menu.

## When you still need JavaScript

This version does not close with Esc or a click outside, and a screen reader announces a checkbox and not a menu button. For a small site it is fine. For a large project take a `<button>` with `aria-expanded` and a few lines of JavaScript.

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-html.html](examples/01-html.html)
- [02-the-wide-screen-version.css](examples/02-the-wide-screen-version.css)
- [03-the-button.css](examples/03-the-button.css)
- [04-the-mobile-version.css](examples/04-the-mobile-version.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
