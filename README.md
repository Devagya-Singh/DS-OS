DS OS
A browser-based personal operating system / interactive portfolio built by Devagya Singh.
DS OS is a highly interactive, edge-to-edge desktop simulation that functions as an interactive portfolio. It features a custom window manager, a dock, interactive desktop icons, a command palette (Cmd+K), and dynamic application windows (Projects Drive, Terminal, Whiteboard, AI Voice Agent, etc.).
Main Technologies Used
* Vanilla HTML5
* Vanilla CSS3 (Custom properties, CSS Grid/Flexbox, Glassmorphism, Responsive UI)
* Vanilla JavaScript (ES6+, DOM manipulation, LocalStorage, Event handling)
* Zero external dependencies or build steps.
How to Run Locally
Because DS OS is built natively for the web without a heavy framework, there is no package manager or build step required.
1. Clone the repository to your local machine.
2. Double-click the index.html file to open it in any modern web browser.
3. Alternatively, for the best experience (to avoid strict CORS issues with future local assets), run a simple local server:
   * using Python: python3 -m http.server
   * using Node/npx: npx serve
How to Build
No build command is necessary. The index.html serves as the final production artifact.
Environment Variables
Currently, no environment variables are required. All interactive elements (like the Whiteboard and Boot Screen) rely exclusively on standard browser APIs (localStorage).
Current Deployment Status
Stable / Feature Complete (Architecture Phase).
Ready for static hosting deployment (e.g., GitHub Pages, Netlify, Vercel).
