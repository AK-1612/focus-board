# Focus Board

A personal task board with a 25 minute focus timer. Tasks and completion status are saved in the browser on the current device.

## Open it

Double-click `index.html` to open the app in your browser.

## Run with Node.js

Install Node.js 22 or newer, then open a terminal in this folder and run:

```sh
npm start
```

Open `http://127.0.0.1:3000` in your browser. Press `Ctrl+C` in the terminal to stop the server. No dependency installation is required. To use another port, run `PORT=3001 npm start` on macOS or Linux.

## Use the board

1. Enter a task and select **Add**.
2. Check a task when finished, or select × to remove it.
3. Select **Start** to begin a focus session. Use **Pause** or **Reset** as needed.

Browser storage is specific to the browser and site address. Opening the file directly and using the local server may show separate task lists.

## Share your project

Create a GitHub repository and upload the files in this folder. For a live page, enable GitHub Pages in the repository settings under **Pages**, choose deployment from the `main` branch and the root folder, and open the published URL when GitHub finishes publishing. The app is static, so `index.html` runs without the Node server on GitHub Pages.

For a workshop submission, use the repository and submission instructions provided by your mentor. Include the live URL and describe what you built in your submission.

## Files

- `index.html` contains the interface, styles, and app logic.
- `server.js` serves the page locally.
- `package.json` defines the start command.
