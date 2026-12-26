# Google Homepage UI Clone
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/Google-UI)

A static front-end recreation of the Google search homepage, built with HTML and CSS. The page reproduces the dark-themed layout, top navigation, centered logo and search bar, search buttons, and footer using local image assets and a small set of responsive CSS rules.

This is a visual front-end exercise, not a Google product or a complete search application. It has no JavaScript application logic, backend, or custom search engine.

## What works

- The search field is associated with a form that submits a `q` query to Google's public search URL using `GET`.
- The top navigation links point to Google destinations such as About, Google Store, Gmail and Images.
- The layout uses CSS Flexbox and custom properties to organize the header, centered search area and footer.
- Footer groups wrap on narrower viewports, with a small-screen ordering adjustment.
- Local assets provide the Google wordmark, menu/search/microphone icons and footer illustration.

The interface text is in Italian, matching the original design.

## What is only a mockup

- The second button, **Mi sento fortunato**, is not connected to the search form in the current HTML and does not implement Google's “I'm Feeling Lucky” behavior.
- The microphone icon is decorative; there is no voice input.
- The menu icon and profile image are visual elements, not interactive Google account or app controls.
- Footer links are placeholders (`#`) rather than working destinations.
- The appearance is a snapshot inspired by Google's homepage, not a pixel-perfect or continuously updated replica.

## Implementation

- `index.html` defines the semantic page sections and search form.
- `style.css` provides the dark palette, layout, hover states, responsive footer and typography.
- `images/` contains the logo, icons and other visual assets.

The search input and first submit button reference a hidden form by its `id`. The form uses `https://www.google.com/search` with the `GET` method, so the browser sends the entered search text as the `q` parameter.

The design uses Poppins from Google Fonts, which requires an internet connection to load. The page itself is otherwise static and has no package manager or build step.

## Run locally

Open `index.html` in a browser, or serve the project with a static web server:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Project history

The current repository has four commits, from April 12 to May 29, 2022. The completed HTML and CSS implementation was added in the April 12 commit, followed immediately by the screenshot; the remaining history consists of README updates.

The broader development history visible in the related early version shows how the page took shape in stages: initial experiments, the top navigation, the centered search area, buttons, and footer, followed by small refinements to the layout and responsive behavior. The `Google-UI` repository preserves the resulting static implementation rather than an application with ongoing features.

## Screenshot

![Google homepage UI clone](https://user-images.githubusercontent.com/87947051/162985229-c2b11187-e9a4-473a-b7e6-8d313c6c50d6.jpg)

## License

This repository is distributed under the MIT License. See [`LICENSE`](LICENSE).
