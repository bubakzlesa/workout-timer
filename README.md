# Workout Timer

A small, standalone workout interval timer. It runs directly in a web browser—no server, Python, or installation required.

## Open it

Open `index.html` in your browser. Your browser keeps the current settings and saved workouts locally.

For PWA install and offline support, serve this folder over HTTP (service workers do not run from `file://`), for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` and use the browser's “Install app” option.

## Use it

1. Enter the exercise name, sets, reps, work time, and rest time.
2. Press **Start** to run the workout. Press it again to pause; **Reset** returns to the first interval.
3. For alternating exercises, enable **Alternate left / right**. Each round runs `Left → Right → Rest`.

For example, use 4 sets, 1 rep, 2 minutes work, and 1 minute rest for four two-minute intervals with a minute between them.

## Saved workouts

Use the **Saved workouts** section to keep named configurations:

- **Save as new** saves the current setup.
- Choose a workout from the dropdown to load it.
- **Update selected** replaces the selected saved workout with the current setup.
- **Delete selected** removes it after confirmation.

Saved workouts are stored only in your browser's local storage. Clearing that browser data, or opening the file in a different browser/profile, will not carry them over.
