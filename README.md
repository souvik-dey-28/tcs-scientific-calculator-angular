<!-- NAV_START -->
> **Navigation:** [🏠 Code (`main`)](https://github.com/souvik-dey-28/tcs-scientific-calculator-angular/tree/main) | [📥 `downloads` Branch](https://github.com/souvik-dey-28/tcs-scientific-calculator-angular/tree/downloads) | [📦 Releases & Assets](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1) | [🌐 Live Web / Download Center](https://souvik-dey-28.github.io/tcs-scientific-calculator-angular/) | [📖 `DOWNLOAD.md`](https://github.com/souvik-dey-28/tcs-scientific-calculator-angular/blob/main/DOWNLOAD.md) | [🚀 Unified Hub](https://github.com/souvik-dey-28/TCS-Scientific-Calculator)
>
> **Direct Assets (`v1.0.1`):** [⬇️ Setup (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) · [⬇️ Installer (.MSI)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) · [⬇️ Portable (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) · [⬇️ Chrome Extension (.ZIP)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) · [🌐 Open Web Calculator](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
<!-- NAV_END -->

# Scientific Calculator (Angular)

An Angular 21 web application port of the original TCS iON Scientific Calculator (`../ScientificCalculator`).

## Download & Prerequisites
- **Node.js (>= 24.0.0 LTS recommended)**: https://nodejs.org/
- **Angular CLI** (installed automatically via `npm install`): https://angular.dev/

Verify installation:
```bash
node -v
npm -v
```

## How to Run & Build
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start development server:
   ```bash
   npm start
   ```
   Open `http://localhost:4200/` in your browser.
3. Build production bundle (outputs to `dist/scientific-calculator/`):
   ```bash
   npm run build
   ```
   The static files in `dist/scientific-calculator/browser/` can be deployed to any static web host (GitHub Pages, Netlify, Vercel, Nginx, Apache).

## Folder Structure
```text
scientific-calculator/
├── src/
│   ├── app/
│   │   ├── calculator/
│   │   │   ├── calculator.component.html   # TCS calculator keypad & Help view markup
│   │   │   ├── calculator.component.css    # TCS layout, colors, and sprite rules
│   │   │   └── calculator.component.ts     # Angular port of oscZenoedited.js engine
│   │   ├── app.component.*                 # Root shell component
│   │   └── app.config.ts                   # Angular app configuration
│   ├── assets/images/Sprite.png            # Header button sprite sheet
│   ├── index.html                          # Entry HTML page
│   ├── main.ts                             # Angular bootstrap entry
│   └── styles.css                          # Global styles
├── dist/                                   # Built production output
├── public/favicon.ico                      # App favicon
├── angular.json                            # Angular CLI workspace config
├── package.json                            # Scripts and dependencies (Angular 21)
├── tsconfig*.json                          # TypeScript configuration
├── README.md                               # Markdown guide
└── DOWNLOAD_AND_GUIDE.txt                  # Plain-text download, structure & improvement guide
```

## Future Improvements
1. Extract calculation logic out of `calculator.component.ts` into a dedicated injectable `CalculatorEngineService` with unit tests (`*.spec.ts`).
2. Add PWA (`@angular/pwa`) support so users can install it directly from Chrome/Edge as an offline desktop web app.
3. Add keyboard shortcut binding toggle, calculation history drawer, and copy-to-clipboard button.
4. Clean up stale `*.log` files (`build*.log`, `error.log`) in the root directory.



## Direct Downloads & Assets (`v1.0.1`)

- **All-in-One Download Portal**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/)
- **Live TCS Web Calculator**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
- **GitHub Releases (All Installers)**: [https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1)

| Download | File Name | Direct Link |
| :--- | :--- | :--- |
| Live Web / Site | Hosted via GitHub Pages | [Open Live App / Page](https://souvik-dey-28.github.io/tcs-scientific-calculator-angular/) |
| Windows Setup Wizard (`.EXE`) | `TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe` (`49.25 MB`) | [Download Setup .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) |
| Windows Installer (`.MSI`) | `TCS-Scientific-Calculator-1.0.1-win-x64.msi` (`48.46 MB`) | [Download .MSI](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) |
| Windows Portable Always-on-Top (`.EXE`) | `TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe` (`133.29 MB`) | [Download Portable .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) |
| Chrome Extension (`.ZIP`) | `tcs-scientific-calculator-chrome-extension.zip` (`30 KB`) | [Download Extension .ZIP](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) |
| Local Download Card (`.HTML`) | `download.html` | [Download HTML](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/download.html) |

> **Why installers are in Releases & `downloads` branch:** GitHub rejects commits containing files over `100 MB` (Portable `.EXE` is `133.29 MB`), so binaries are served directly through **GitHub Releases** and linked from [`downloads`](https://github.com/souvik-dey-28/tcs-scientific-calculator-angular/tree/downloads) & [`DOWNLOAD.md`](./DOWNLOAD.md).