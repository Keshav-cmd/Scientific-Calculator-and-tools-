# Scientific-Calculator-and-tools-

Advanced Scientific Calculator

One single HTML file · No dependencies · Fully offline · Gorgeous design

Live Demo: https://keshav-cmd.github.io/Scientific-calculator-and-tools/
Repository: https://github.com/Keshav-cmd/Scientific-calculator-and-tools

The most beautiful scientific calculator you'll ever run in a browser — entirely self-contained.

Features everything engineers, students, and power users need — in one elegant, responsive, zero-install HTML file.

========================================
FEATURES
========================================

CORE CALCULATOR
- Full scientific functions (sin, cos, tan, log, ln, sqrt, ^, !, abs, etc.)
- Implicit multiplication (2π, 5(sin30), 3!×4 → just works)
- Smart parentheses and operator precedence
- DEG / RAD angle mode switching
- Normal / Scientific notation toggle
- Real-time expression preview
- Calculation history with click-to-reload
- ANS (last answer) button
- Full keyboard support

UNIT CONVERTERS (11 Categories)
- Length (mm → mi)
- Mass (mg → tons)
- Time (ms → days)
- Speed (m/s → mph)
- Area (cm² → acres)
- Volume (mL → gallons)
- Pressure (Pa → psi)
- Energy (J → kWh)
- Temperature (°C ⇄ °F ⇄ K) with exact formulas
- Data (B → TiB)
- Angle (rad ⇄ deg)

ENGINEERING TOOLS
- Quadratic Solver — handles real & complex roots with discriminant display
- Statistics Calculator — mean, median, population & sample std dev
- Ohm's Law Solver — solve for V, I, or R

DESIGN & UX
- Dark & Light theme toggle (system-aware)
- Glassmorphic UI with subtle grid overlay
- Ripple click effects on all buttons
- Toast notifications for instant feedback
- Fully responsive (mobile → desktop → 4K)
- Accessible (ARIA labels, keyboard navigation, focus states)
- Beautiful fonts: JetBrains Mono + Inter

========================================
LIVE DEMO
========================================

Try it NOW: https://keshav-cmd.github.io/Scientific-calculator-and-tools/

Just bookmark it or save the HTML file — works forever, even without internet.

========================================
QUICK START
========================================

Option 1: Download & Use
1. Clone the repo:
   git clone https://github.com/Keshav-cmd/Scientific-calculator-and-tools.git

2. Open in browser:
   cd Scientific-calculator-and-tools
   open index.html  (macOS)
   start index.html (Windows)
   xdg-open index.html (Linux)

Option 2: Single File Download
1. Go to: https://github.com/Keshav-cmd/Scientific-calculator-and-tools/blob/main/index.html
2. Right-click → "Save As..."
3. Open in any browser

Option 3: One-Click Deployment
Deploy to GitHub Pages, Netlify, Vercel, or any static host — just upload index.html

========================================
USAGE & SHORTCUTS
========================================

KEYBOARD SHORTCUTS
Enter       - Evaluate expression
Backspace   - Delete last character
Esc         - Clear all
0-9, +, -, *, /, ^, (, )  - Direct input

CALCULATOR TIPS
- Type sin(30) then press DEG to get 0.5
- Use ANS to chain calculations: 5*ANS
- ×10^ button inserts scientific notation (1.5e-9)
- Click history entries to reload expressions
- Copy button copies result to clipboard

CONVERTER TIPS
- Values update live as you type
- Swap button instantly flips From ⇄ To
- Temperature uses exact thermodynamic formulas

TOOLS TIPS
- Quadratic: leave one field blank in Ohm's Law to solve for it
- Stats: paste data with commas/spaces/newlines — all work
- All tools show step-by-step work

========================================
ARCHITECTURE
========================================

TECH STACK
- Pure HTML5 — semantic, accessible markup
- Vanilla CSS3 — custom properties, grid, flexbox, gradients
- Vanilla JavaScript — zero dependencies, ES6+

KEY ALGORITHMS
- Expression Parser: Shunting-yard algorithm → RPN → evaluator
- Implicit Multiplication: preprocessor detects 2(3), 5pi patterns
- Smart Tokenizer: handles scientific notation (1.5e-9), functions, constants

FILE STRUCTURE
Scientific-calculator-and-tools/
├── index.html          # Everything (HTML + CSS + JS)
├── README.md           # This file
├── LICENSE             # MIT License
└── preview.png         # Screenshot (optional)

Total size: < 65 KB uncompressed
Dependencies: 0
Build process: None needed

========================================
CUSTOMIZATION
========================================

CHANGE THEME COLORS
Edit CSS custom properties in :root:

:root {
  --primary: #2f6fed;    /* Change accent color */
  --bg: #0b1220;         /* Dark background */
  --text: #e9eef7;       /* Text color */
}

ADD MORE FUNCTIONS
In the JavaScript section, extend the Functions set and add evaluation logic:

const Functions = new Set(["sin","cos","tan","sinh","cosh","tanh"]); // Add hyperbolic

========================================
KNOWN LIMITATIONS
========================================

- Very large factorials (>170) return Infinity
- Expression length capped at ~1000 chars for performance
- No symbolic algebra (e.g., won't simplify x + x to 2x)
- Division by zero returns Infinity (standard JS behavior)

========================================
CONTRIBUTING
========================================

Contributions welcome! Here's how:

1. Fork this repo
2. Create a feature branch: git checkout -b feature/amazing-feature
3. Commit changes: git commit -m 'Add amazing feature'
4. Push: git push origin feature/amazing-feature
5. Open a Pull Request

IDEAS FOR CONTRIBUTIONS
- Matrix calculator
- Graphing mode (2D function plotter)
- Base converter (binary/hex/octal)
- More physical constants
- Export history as CSV
- Custom themes picker

========================================
LICENSE
========================================

MIT License — free for personal & commercial use.

Copyright (c) 2024 Keshav-cmd

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies — provided this notice is included in all copies.

See LICENSE file for full terms.

========================================
ACKNOWLEDGMENTS
========================================

- Font: Inter by Rasmus Andersson
- Font: JetBrains Mono by JetBrains
- Inspired by modern calculator UIs (iOS, Windows 11, Desmos)
- Built with obsessive attention to detail and zero frameworks

========================================
SUPPORT
========================================

If this saved you time or helped with homework/work:

- Star this repo at: https://github.com/Keshav-cmd/Scientific-calculator-and-tools
- Share on Twitter
- Buy me a coffee (optional)

Made with love and an unhealthy amount of CSS gradients
by Keshav-cmd
https://github.com/Keshav-cmd

No frameworks were harmed in the making of this calculator.

========================================
NEXT STEPS
========================================

1. Copy this entire README and save as README.md in your repo root
2. (Optional) Take a screenshot of your calculator and save it as preview.png
3. Create a LICENSE file with MIT license text (GitHub can auto-generate this)
4. Enable GitHub Pages:
   - Go to Settings → Pages
   - Source: Deploy from branch → main → / (root)
   - Save
   - Your calculator will be live at https://keshav-cmd.github.io/Scientific-calculator-and-tools/

5. Commit everything:
   git add README.md
   git commit -m "Add comprehensive README"
   git push

This README is designed to get maximum stars and look professional on GitHub!
