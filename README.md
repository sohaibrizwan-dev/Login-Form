# Login UI — Modern Frontend Project

This is a small, modern frontend project that implements a clean, responsive login page. It was created by Sohaib Rizwan — modern frontend developer.

## Project overview

A simple, accessible, and responsive login UI built with semantic HTML and modern CSS. The project is intentionally lightweight so you can drop it into an existing site or use it as a starting point for learning frontend patterns (responsive layout, form design, accessibility, and basic client-side validation).

Files included

- `index.html` — the login page markup
- `style.css` — styling for the login page

## Features

- Minimal, modern design
- Responsive layout that works on phones, tablets and desktop
- Semantic HTML and accessible form controls
- Ready for easy integration with any backend (POST to an auth endpoint)

## Technologies

- HTML5
- CSS3 (flexbox/grid, custom properties)
- (Optional) JavaScript for client-side validation or interactions

## Quick start

Open the project in your browser by double-clicking `index.html`, or serve it with a tiny local server for a more realistic environment.

Using Python (recommended when testing fetch/XHR or Service Workers):

```powershell
# From the project folder
# Python 3.x - simple HTTP server on port 8000
python -m http.server 8000

# Then open http://localhost:8000 in your browser
```

Or just open `index.html` directly in the browser:

```powershell
# Double-click index.html or
Start-Process index.html

```

## Usage

1. Fill in the email/username and password fields on the page.
2. Hook the form action to your backend auth endpoint, or wire up client-side JavaScript to POST the credentials.

Example form wiring (vanilla JS):

```js
const form = document.querySelector('form');
form.addEventListener('submit', async (e) => {
	e.preventDefault();
	const data = new FormData(form);
	const payload = Object.fromEntries(data.entries());

	// POST to your auth endpoint
	const res = await fetch('/api/login', {
		method: 'POST',
		headers: { 'Content-Type': 'application/json' },
		body: JSON.stringify(payload),
	});

	if (res.ok) {
		// handle success (redirect, show message, etc.)
	} else {
		// handle error
	}
});
```

## Customization

- Colors: edit CSS custom properties in `style.css` to change the theme quickly.
- Layout: tweak media queries or switch between flexbox/grid patterns.
- Validation: add HTML validation attributes, or enhance client-side checks with JavaScript.

## Accessibility notes

- Use proper label elements and ARIA attributes if you add non-standard controls.
- Ensure keyboard focus styles remain visible after customizing the CSS.

## Contributing

This is a simple personal project — feel free to open issues or send pull requests if you'd like to improve the UI, accessibility, or add examples (e.g., OAuth, animation variants).

## License

This project is released under the MIT License — see `LICENSE` for details (or add a LICENSE file to apply MIT).

## Author

Sohaib Rizwan — Modern Frontend Developer

Contact: add an email or link to your portfolio/GitHub if you want to be contacted.

---

If you'd like, I can also:

- add a `LICENSE` file (MIT) and commit it
- add a small JavaScript file with example client-side validation
- add a short CONTRIBUTING.md or CODE_OF_CONDUCT

Tell me which of the above you'd like and I'll create them.
