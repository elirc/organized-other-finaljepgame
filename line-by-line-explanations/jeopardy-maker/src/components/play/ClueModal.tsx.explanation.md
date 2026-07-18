# Line-by-Line Explanation: `jeopardy-maker\src\components\play\ClueModal.tsx`

Senior-dev teaching notes for every original line in this file.

Total source lines: 183

- L1: `"use client";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L2: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L3: `import { useState, useEffect, useRef } from "react";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L5: `interface Player {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L6: `  id: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L7: `  name: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L8: `  score: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L9: `  order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L10: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L11: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L12: `interface ClueModalProps {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L13: `  question: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L14: `  answer: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L15: `  value: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L16: `  players: Player[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L17: `  originRect: DOMRect | null;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L18: `  onScore: (playerOrder: number, correct: boolean) => void;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L19: `  onClose: () => void;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L20: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L21: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L22: `export default function ClueModal({`
  Explanation: Exports the module's primary API; consumers can import it without named braces.
- L23: `  question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L24: `  answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L25: `  value,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: `  players,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: `  originRect,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L28: `  onScore,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L29: `  onClose,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L30: `}: ClueModalProps) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L31: `  const [showAnswer, setShowAnswer] = useState(false);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L32: `  const [scored, setScored] = useState(false);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L33: `  const [expanded, setExpanded] = useState(false);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L34: `  const modalRef = useRef<HTMLDivElement>(null);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L35: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L36: `  // Trigger expansion animation on mount`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L37: `  useEffect(() => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L38: `    // Small delay to allow initial position render, then expand`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L39: `    const timer = requestAnimationFrame(() => {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L40: `      requestAnimationFrame(() => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L41: `        setExpanded(true);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L42: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L43: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L44: `    return () => cancelAnimationFrame(timer);`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L45: `  }, []);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L46: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L47: `  // Compute the initial transform (from cell to fullscreen)`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L48: `  const getInitialTransform = () => {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L49: `    if (!originRect) return {};`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L50: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L51: `    const vw = window.innerWidth;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L52: `    const vh = window.innerHeight;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L53: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L54: `    // Scale factor: cell size / viewport size`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L55: `    const scaleX = originRect.width / vw;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L56: `    const scaleY = originRect.height / vh;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L57: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L58: `    // Translation: from center of viewport to center of cell`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L59: `    const cellCenterX = originRect.left + originRect.width / 2;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L60: `    const cellCenterY = originRect.top + originRect.height / 2;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L61: `    const viewCenterX = vw / 2;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L62: `    const viewCenterY = vh / 2;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L63: `    const translateX = cellCenterX - viewCenterX;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L64: `    const translateY = cellCenterY - viewCenterY;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L65: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L66: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L67: `      transform: \`translate(${translateX}px, ${translateY}px) scale(${scaleX}, ${scaleY})\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L68: `      borderRadius: "4px",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L69: `      borderWidth: "3px",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L70: `      borderStyle: "solid",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L71: `      borderColor: "var(--cell-border-light)",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L72: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L73: `  };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L74: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L75: `  const expandedStyle = {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L76: `    transform: "translate(0, 0) scale(1, 1)",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L77: `    borderRadius: "0",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L78: `    borderWidth: "0px",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L79: `    borderStyle: "solid" as const,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L80: `    borderColor: "transparent",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L81: `  };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L82: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L83: `  const initialStyle = originRect ? getInitialTransform() : {};`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L84: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L85: `  return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L86: `    <>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L87: `      {/* Backdrop with blur */}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L88: `      <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L89: `        className={\`fixed inset-0 z-40 bg-black/50 clue-modal-overlay transition-opacity duration-300 ${`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L90: `          expanded ? "opacity-100" : "opacity-0"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L91: `        }\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L92: `      />`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L93: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L94: `      {/* Modal */}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L95: `      <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L96: `        ref={modalRef}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L97: `        className="fixed inset-0 z-50 bg-[var(--board-bg)] flex flex-col items-center justify-center clue-modal-expanding"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L98: `        style={expanded ? expandedStyle : initialStyle}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L99: `      >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L100: `        <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L101: `          className={\`text-center max-w-2xl w-full px-8 transition-opacity duration-300 ${`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L102: `            expanded ? "opacity-100" : "opacity-0"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L103: `          }\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L104: `        >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L105: `          <div className="gold-glow text-sm font-semibold mb-4">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L106: `            ${value}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L107: `          </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L108: `          <p className="text-white text-2xl md:text-3xl font-light leading-relaxed mb-8 uppercase">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L109: `            {question}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L110: `          </p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L111: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L112: `          {!showAnswer && !scored && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L113: `            <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L114: `              onClick={() => setShowAnswer(true)}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L115: `              className="animate-fade-in bg-white/10 text-white px-6 py-3 rounded-lg text-lg hover:bg-white/20 transition-colors mb-8"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L116: `            >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L117: `              Show Answer`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L118: `            </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L119: `          )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L120: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L121: `          {showAnswer && !scored && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L122: `            <div className="animate-fade-in-up">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L123: `              <div className="bg-white/10 rounded-lg p-6 mb-8">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L124: `                <p className="gold-glow-strong text-xl font-semibold">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L125: `                  {answer}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L126: `                </p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L127: `              </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L128: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L129: `              <div className="mb-4">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L130: `                <p className="text-gray-400 text-sm mb-3">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L131: `                  Who answered? (or &quot;No Answer&quot; to skip)`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L132: `                </p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L133: `                <div className="flex flex-wrap justify-center gap-3 mb-4">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L134: `                  {players.map((player) => (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L135: `                    <div key={player.id} className="flex gap-2">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L136: `                      <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L137: `                        onClick={() => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L138: `                          onScore(player.order, true);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L139: `                          setScored(true);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L140: `                        }}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L141: `                        className="bg-green-600 hover:bg-green-500 text-white px-4 py-2 rounded text-sm transition-colors"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L142: `                      >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L143: `                        {player.name} ✓`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L144: `                      </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L145: `                      <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L146: `                        onClick={() => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L147: `                          onScore(player.order, false);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L148: `                          setScored(true);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L149: `                        }}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L150: `                        className="bg-red-600 hover:bg-red-500 text-white px-4 py-2 rounded text-sm transition-colors"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L151: `                      >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L152: `                        {player.name} ✗`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L153: `                      </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L154: `                    </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L155: `                  ))}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L156: `                </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L157: `                <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L158: `                  onClick={onClose}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L159: `                  className="text-gray-400 hover:text-white text-sm transition-colors"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L160: `                >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L161: `                  No Answer (close clue)`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L162: `                </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L163: `              </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L164: `            </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L165: `          )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L166: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L167: `          {scored && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L168: `            <div className="text-center animate-fade-in">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L169: `              <p className="text-green-400 mb-4">Score recorded!</p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L170: `              <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L171: `                onClick={onClose}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L172: `                className="bg-white/10 text-white px-6 py-3 rounded-lg hover:bg-white/20 transition-colors"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L173: `              >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L174: `                Back to Board`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L175: `              </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L176: `            </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L177: `          )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L178: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L179: `      </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L180: `    </>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L181: `  );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L182: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L183: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
