# Sudoku Photo Solver (GitHub Pages)

This is a browser-only photo solver based on OpenCV.js, Tesseract.js and a backtracking Sudoku solver. It can recognise a screenshot/photo, validate the clues and show the solution. New output actions copy the solution as an 81-character row-major string or as JSON.

## Deploy to GitHub Pages

1. Create a GitHub repository, for example `sudoku-photo-solver`.
2. Upload `index.html`, `app.js`, `styles.css` to the repository root (not inside an extra nested folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for Pages to publish. Open the provided `https://<username>.github.io/<repo>/` URL on your iPhone in Safari.
6. Use **Choose photo** and select a screenshot from Photos, then tap **Recognise and solve**.

The page is static. GitHub Pages does not run a server endpoint or accept an image upload via a POST API. OpenCV and Tesseract load from public CDNs, so an internet connection is required. The screenshot is processed in the browser by this page.

## Siri / Shortcuts: what is and isn't possible

A phrase such as **“Hey Siri, solve this puzzle”** can launch a Shortcut. However, iOS Shortcuts does not provide general-purpose control of another app's screen: a shortcut cannot reliably inspect the Sudoku.com app's pixels, send its screenshot into an arbitrary GitHub Pages file picker, then tap 50–60 cells and number buttons in the Sudoku.com app. The app also does not expose a documented shortcut action/API for entering a solved grid.

So, with this GitHub Pages project alone, a fully hands-free screenshot → OCR → fill-in-Sudoku.com-app workflow is not available. A realistic current workflow is assisted:

1. In Shortcuts, create a shortcut named **Solve this puzzle** and add it to Siri.
2. Add **Take Screenshot** if that action is available on your iOS version; otherwise use the iPhone screenshot buttons.
3. Add **Save to Photo Album** so the screenshot is easy to find.
4. Add **Open URL** with your published GitHub Pages URL.
5. Say “Hey Siri, solve this puzzle”; in Safari choose the saved screenshot, solve it, then use **Copy 81 digits**.
6. Return to Sudoku.com and enter the digits manually. The copied string is ordered row 1 left-to-right, then row 2, and so on; it includes the original clue digits too.

The Shortcut can open the solver and save the screenshot, but it cannot automatically attach that screenshot to the static page. The photo selection and entering the solution remain manual.

## What is required for full automation

A full workflow needs two separate capabilities:

- **Image-to-solution bridge:** a service that receives the screenshot from Shortcuts and returns a verified 81-digit solution. GitHub Pages alone cannot do this server-side. You could add a small API (for example, a Cloudflare Worker) plus an OCR engine or a vision/OCR provider. Protect the endpoint with authentication and avoid uploading screenshots to a third party unless you are comfortable with its privacy policy.
- **Sudoku.com input interface:** the target app must expose an API/App Intent or a supported input mechanism. Otherwise iOS prevents a normal Shortcut from programmatically tapping arbitrary app controls. Using the Sudoku.com website in a desktop browser with computer automation is a different approach, not an iPhone Shortcut.

## Accuracy and testing

OCR can misread a digit even when the resulting Sudoku is solvable. Check the detected clue grid against the screenshot before relying on the solution. Test with clear, straight-on screenshots and confirm the copied 81 digits align with the board.
