# Line-by-Line Explanation: `jeopardy-maker\src\app\globals.css`

Senior-dev teaching notes for every original line in this file.

Total source lines: 159

- L1: `@import "tailwindcss";`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L2: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L3: `:root {`
  Explanation: Targets the document root, commonly used to define global CSS variables.
- L4: `  --background: #0a0a2e;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L5: `  --foreground: #e2e8f0;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L6: `  --jeopardy-blue: #060ce9;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L7: `  --jeopardy-blue-light: #1a1aff;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L8: `  --jeopardy-gold: #ffcc00;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L9: `  --jeopardy-gold-dark: #cc9900;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L10: `  --board-bg: #060ce9;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L11: `  --clue-bg: #060ce9;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L12: `  --clue-hover: #1a1aff;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L13: `  --header-bg: #000033;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L14: `  --cell-border-light: #2a2aff;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L15: `  --cell-border-dark: #0004a8;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L16: `  --cell-revealed: #040440;`
  Explanation: Defines a CSS custom property (variable); this centralizes theming and spacing decisions.
- L17: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L18: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L19: `html,`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L20: `body {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L21: `  max-width: 100vw;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L22: `  overflow-x: hidden;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L23: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L24: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L25: `body {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L26: `  color: var(--foreground);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L27: `  background: var(--background);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L28: `  font-family: var(--font-geist-sans), Arial, Helvetica, sans-serif;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L29: `  -webkit-font-smoothing: antialiased;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L30: `  -moz-osx-font-smoothing: grayscale;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L31: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L32: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L33: `* {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L34: `  box-sizing: border-box;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L35: `  padding: 0;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L36: `  margin: 0;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L37: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L38: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L39: `a {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L40: `  color: inherit;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L41: `  text-decoration: none;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L42: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L43: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L44: `/* ─── Jeopardy Tile (3D beveled look) ─── */`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L45: `.jeopardy-tile {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L46: `  background: var(--clue-bg);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L47: `  border: 3px solid;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L48: `  border-color: var(--cell-border-light) var(--cell-border-dark) var(--cell-border-dark) var(--cell-border-light);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L49: `  box-shadow: inset 0 0 12px rgba(0, 0, 0, 0.4);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L50: `  transition: transform 0.15s ease, box-shadow 0.15s ease;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L51: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L52: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L53: `.jeopardy-tile:hover {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L54: `  transform: scale(1.04);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L55: `  box-shadow: inset 0 0 12px rgba(0, 0, 0, 0.4), 0 0 16px rgba(255, 204, 0, 0.25);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L56: `  z-index: 2;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L57: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L58: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L59: `.jeopardy-tile-header {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L60: `  background: var(--clue-bg);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L61: `  border: 3px solid;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L62: `  border-color: var(--cell-border-light) var(--cell-border-dark) var(--cell-border-dark) var(--cell-border-light);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L63: `  box-shadow: inset 0 0 8px rgba(0, 0, 0, 0.3);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L64: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L65: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L66: `.jeopardy-tile-revealed {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L67: `  background: var(--cell-revealed);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L68: `  border: 3px solid rgba(255, 255, 255, 0.05);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L69: `  box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.6);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L70: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L71: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L72: `/* ─── Gold Glow Text ─── */`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L73: `.gold-glow {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L74: `  color: var(--jeopardy-gold);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L75: `  text-shadow: 0 0 8px rgba(255, 204, 0, 0.6), 0 0 20px rgba(255, 204, 0, 0.3);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L76: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L77: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L78: `.gold-glow-strong {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L79: `  color: var(--jeopardy-gold);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L80: `  text-shadow: 0 0 10px rgba(255, 204, 0, 0.8), 0 0 30px rgba(255, 204, 0, 0.4), 0 0 60px rgba(255, 204, 0, 0.2);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L81: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L82: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L83: `/* ─── Keyframe Animations ─── */`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L84: `@keyframes fade-in {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L85: `  from { opacity: 0; }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L86: `  to { opacity: 1; }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L87: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L88: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L89: `@keyframes fade-in-up {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L90: `  from { opacity: 0; transform: translateY(20px); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L91: `  to { opacity: 1; transform: translateY(0); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L92: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L93: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L94: `@keyframes scale-in {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L95: `  from { opacity: 0; transform: scale(0.8); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L96: `  to { opacity: 1; transform: scale(1); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L97: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L98: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L99: `@keyframes dd-entrance {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L100: `  0% { opacity: 0; transform: scale(0.3); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L101: `  50% { opacity: 1; transform: scale(1.1); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L102: `  70% { transform: scale(0.95); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L103: `  100% { transform: scale(1); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L104: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L105: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L106: `@keyframes dd-glow {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L107: `  0%, 100% {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L108: `    box-shadow: 0 0 20px rgba(255, 204, 0, 0.4), inset 0 0 20px rgba(255, 204, 0, 0.1);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L109: `    border-color: var(--jeopardy-gold);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L110: `  }`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L111: `  50% {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L112: `    box-shadow: 0 0 40px rgba(255, 204, 0, 0.7), inset 0 0 30px rgba(255, 204, 0, 0.2);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L113: `    border-color: #fff3a0;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L114: `  }`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L115: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L116: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L117: `@keyframes gold-pulse {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L118: `  0%, 100% { text-shadow: 0 0 10px rgba(255, 204, 0, 0.6), 0 0 30px rgba(255, 204, 0, 0.3); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L119: `  50% { text-shadow: 0 0 20px rgba(255, 204, 0, 0.9), 0 0 50px rgba(255, 204, 0, 0.5), 0 0 80px rgba(255, 204, 0, 0.2); }`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L120: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L121: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L122: `/* ─── Animation Utilities ─── */`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L123: `.animate-fade-in {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L124: `  animation: fade-in 0.3s ease-out;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L125: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L126: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L127: `.animate-fade-in-up {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L128: `  animation: fade-in-up 0.4s ease-out;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L129: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L130: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L131: `.animate-scale-in {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L132: `  animation: scale-in 0.3s ease-out;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L133: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L134: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L135: `.animate-dd-entrance {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L136: `  animation: dd-entrance 0.6s ease-out;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L137: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L138: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L139: `.animate-dd-glow {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L140: `  animation: dd-glow 1.5s ease-in-out infinite;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L141: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L142: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L143: `.animate-gold-pulse {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L144: `  animation: gold-pulse 2s ease-in-out infinite;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L145: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L146: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L147: `/* ─── Clue Modal Transition ─── */`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L148: `.clue-modal-overlay {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L149: `  backdrop-filter: blur(6px);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L150: `  -webkit-backdrop-filter: blur(6px);`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L151: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L152: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L153: `.clue-modal-expanding {`
  Explanation: Starts a selector block; everything until the closing brace styles this selector.
- L154: `  transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1),`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L155: `              border-radius 0.35s cubic-bezier(0.4, 0, 0.2, 1),`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L156: `              border-width 0.35s ease;`
  Explanation: Adds supporting CSS syntax for the current rule; keep style rules grouped by responsibility.
- L157: `  will-change: transform;`
  Explanation: Sets a CSS declaration; property-value pairs control visual behavior for the current selector.
- L158: `}`
  Explanation: Ends the current selector block; keeping braces aligned avoids accidental style leakage.
- L159: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
