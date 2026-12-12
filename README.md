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
