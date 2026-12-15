# GRIDIRON 27 — Windows PC Edition

Original arcade-style American football game for Windows 10/11. This is an unofficial fan-made project and is not affiliated with EA Sports or the NFL.

## Controls
- Keyboard: WASD or arrow keys to move; Space to throw/catch.
- Controller: left stick to move; A / Cross to throw/catch; Start / Menu to snap the ball.
- Select RUN, PASS, DEEP PASS, or FIELD GOAL using the on-screen buttons.

## Build the Windows installer on your own PC
1. Install Node.js 22 LTS from https://nodejs.org/
2. Extract this project.
3. Open PowerShell in the project folder.
4. Run:
   ```powershell
   npm install
   npm run dist
   ```
5. Find `GRIDIRON-27-Setup-1.0.0.exe` in the `dist` folder.

## Build the EXE using GitHub (no local build needed)
1. Create a public GitHub repository and upload all files from this project, including `.github/workflows/build-windows.yml`.
2. On GitHub, open **Actions** and select **Build Windows installer**.
3. Click **Run workflow**.
4. When it finishes, open the workflow run and download the `GRIDIRON-27-Windows-Installer` artifact. The artifact contains the Windows `.exe` installer.

To publish a downloadable installer for everyone, create a GitHub Release and attach the generated `.exe` file.

## Browser play link
The same `index.html` can be hosted using GitHub Pages (Settings → Pages → Deploy from a branch → main → /(root)). The downloadable Windows app is built separately by the workflow above.
