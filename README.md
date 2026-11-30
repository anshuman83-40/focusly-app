# Focusly

A simple, mobile-friendly to-do list and meal tracker that works offline and installs on Android.

**[Live app](https://anshuman83-40.github.io/focusly-app/)**

## Features

- **Tasks** with a due date, priority (high / medium / low) and category
- **Filters** for all, today, upcoming and completed tasks, plus a progress ring showing how much is done
- **Meal tracker** with daily totals for calories, protein, carbs and fat, and an optional photo per meal
- **Nutrition calculator**: pick a food from a built-in list of about 45 common foods (many Indian dishes), enter grams or millilitres, and the nutrition fields fill in automatically
- **Dark mode** toggle
- **Works offline** and can be installed as an app (PWA with a service worker)

All data is saved in your browser's `localStorage`; nothing is sent to a server.

## Run locally

It is plain HTML, CSS and JavaScript with no build step. Serve the folder with any static server, for example:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## License

[MIT](LICENSE)
