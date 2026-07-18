# Line-by-Line Explanation: `jeopardy-maker\src\components\play\Board.tsx`

Senior-dev teaching notes for every original line in this file.

Total source lines: 107

- L1: `"use client";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L2: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L3: `import { useRef, useCallback } from "react";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L5: `interface Category {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L6: `  id: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L7: `  name: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L8: `  order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L9: `  clues: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L10: `    id: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L11: `    order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L12: `    value: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L13: `    dailyDouble: boolean;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L14: `  }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L15: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L16: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L17: `interface BoardProps {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L18: `  categories: Category[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L19: `  revealedClueIds: Set<string>;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L20: `  onSelectClue: (clueId: string, rect: DOMRect) => void;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L21: `  fillHeight?: boolean;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L22: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L23: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L24: `export default function Board({`
  Explanation: Exports the module's primary API; consumers can import it without named braces.
- L25: `  categories,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: `  revealedClueIds,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: `  onSelectClue,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L28: `  fillHeight = false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L29: `}: BoardProps) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L30: `  const sortedCategories = [...categories].sort((a, b) => a.order - b.order);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L31: `  const rows = [1, 2, 3, 4, 5];`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L32: `  const cellRefs = useRef<Map<string, HTMLButtonElement>>(new Map());`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L33: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L34: `  const handleCellClick = useCallback(`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L35: `    (clueId: string) => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L36: `      const el = cellRefs.current.get(clueId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L37: `      if (el) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L38: `        const rect = el.getBoundingClientRect();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L39: `        onSelectClue(clueId, rect);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L40: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L41: `    },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L42: `    [onSelectClue]`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L43: `  );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L44: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L45: `  return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L46: `    <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L47: `      className={\`grid grid-cols-6 gap-[2px] bg-black rounded-lg overflow-hidden ${`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L48: `        fillHeight ? "h-full" : ""`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L49: `      }\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L50: `      style={fillHeight ? { gridTemplateRows: "auto repeat(5, 1fr)" } : undefined}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L51: `    >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L52: `      {/* Category headers */}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L53: `      {sortedCategories.map((cat) => (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L54: `        <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L55: `          key={cat.id}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L56: `          className="jeopardy-tile-header flex items-center justify-center p-3 min-h-[60px]"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L57: `        >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L58: `          <span className="text-white text-sm font-bold uppercase tracking-wide text-center leading-tight">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L59: `            {cat.name}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L60: `          </span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L61: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L62: `      ))}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L63: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L64: `      {/* Clue tiles */}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L65: `      {rows.map((order) =>`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L66: `        sortedCategories.map((cat) => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L67: `          const clue = cat.clues.find((c) => c.order === order);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L68: `          if (!clue) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L69: `            return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L70: `              <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L71: `                key={\`${cat.id}-${order}\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L72: `                className="jeopardy-tile-revealed"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L73: `              />`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L74: `            );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L75: `          }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L76: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L77: `          const revealed = revealedClueIds.has(clue.id);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L78: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L79: `          if (revealed) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L80: `            return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L81: `              <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L82: `                key={clue.id}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L83: `                className="jeopardy-tile-revealed"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L84: `              />`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L85: `            );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L86: `          }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L87: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L88: `          return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L89: `            <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L90: `              key={clue.id}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L91: `              ref={(el) => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L92: `                if (el) cellRefs.current.set(clue.id, el);`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L93: `              }}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L94: `              onClick={() => handleCellClick(clue.id)}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L95: `              className="jeopardy-tile flex items-center justify-center cursor-pointer relative"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L96: `            >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L97: `              <span className="gold-glow font-bold text-2xl md:text-3xl">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L98: `                ${clue.value}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L99: `              </span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L100: `            </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L101: `          );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L102: `        })`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L103: `      )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L104: `    </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L105: `  );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L106: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L107: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
