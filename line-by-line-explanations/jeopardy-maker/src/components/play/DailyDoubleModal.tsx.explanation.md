# Line-by-Line Explanation: `jeopardy-maker\src\components\play\DailyDoubleModal.tsx`

Senior-dev teaching notes for every original line in this file.

Total source lines: 165

- L1: `"use client";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L2: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L3: `import { useState } from "react";`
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
- L12: `interface DailyDoubleModalProps {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L13: `  question: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L14: `  answer: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L15: `  players: Player[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L16: `  highestBoardValue: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L17: `  onSubmitWager: (playerOrder: number, wager: number) => void;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L18: `  onScore: (correct: boolean) => void;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L19: `  onCancel: () => void;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L20: `  // If wager is already set, show clue`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L21: `  wagerState?: { playerOrder: number; wager: number } | null;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L22: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L23: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L24: `export default function DailyDoubleModal({`
  Explanation: Exports the module's primary API; consumers can import it without named braces.
- L25: `  question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: `  answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: `  players,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L28: `  highestBoardValue,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L29: `  onSubmitWager,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L30: `  onScore,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L31: `  onCancel,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L32: `  wagerState,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L33: `}: DailyDoubleModalProps) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L34: `  const [selectedPlayer, setSelectedPlayer] = useState<number>(`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L35: `    players[0]?.order ?? 0`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L36: `  );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L37: `  const [wager, setWager] = useState(5);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L38: `  const [showAnswer, setShowAnswer] = useState(false);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L39: `  const [submitting, setSubmitting] = useState(false);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L40: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L41: `  const activePlayer = players.find((p) => p.order === (wagerState?.playerOrder ?? selectedPlayer));`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L42: `  const maxWager = activePlayer`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L43: `    ? Math.max(activePlayer.score, highestBoardValue)`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L44: `    : highestBoardValue;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L45: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L46: `  if (!wagerState) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L47: `    // Wager entry phase with dramatic entrance`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L48: `    return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L49: `      <div className="fixed inset-0 bg-[var(--board-bg)] flex flex-col items-center justify-center z-50 p-8">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L50: `        <div className="text-center max-w-lg w-full animate-dd-entrance">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L51: `          {/* Glowing container */}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L52: `          <div className="border-2 border-[var(--jeopardy-gold)] rounded-xl p-8 animate-dd-glow">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L53: `            <h2 className="text-5xl font-bold gold-glow-strong mb-8 animate-gold-pulse">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L54: `              DAILY DOUBLE!`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L55: `            </h2>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L56: `            <div className="space-y-6">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L57: `              <div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L58: `                <label className="block text-gray-400 text-sm mb-2">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L59: `                  Select Player`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L60: `                </label>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L61: `                <div className="flex flex-wrap justify-center gap-2">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L62: `                  {players.map((p) => (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L63: `                    <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L64: `                      key={p.order}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L65: `                      onClick={() => setSelectedPlayer(p.order)}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L66: `                      className={\`px-4 py-2 rounded text-sm transition-colors ${`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L67: `                        selectedPlayer === p.order`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L68: `                          ? "bg-[var(--jeopardy-gold)] text-[var(--header-bg)] font-semibold"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L69: `                          : "bg-gray-700 text-white hover:bg-gray-600"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L70: `                      }\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L71: `                    >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L72: `                      {p.name} (${p.score.toLocaleString()})`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L73: `                    </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L74: `                  ))}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L75: `                </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L76: `              </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L77: `              <div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L78: `                <label className="block text-gray-400 text-sm mb-2">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L79: `                  Wager (min $5, max ${maxWager.toLocaleString()})`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L80: `                </label>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L81: `                <input`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L82: `                  type="number"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L83: `                  value={wager}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L84: `                  onChange={(e) => setWager(Number(e.target.value))}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L85: `                  min={5}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L86: `                  max={maxWager}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L87: `                  className="w-48 bg-gray-700 text-white text-center text-xl rounded px-4 py-3 focus:outline-none focus:ring-2 focus:ring...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L88: `                />`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L89: `              </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L90: `              <div className="flex justify-center gap-4">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L91: `                <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L92: `                  onClick={onCancel}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L93: `                  className="text-gray-400 hover:text-white text-sm px-4 py-2 transition-colors"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L94: `                >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L95: `                  Cancel`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L96: `                </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L97: `                <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L98: `                  onClick={() => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L99: `                    setSubmitting(true);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L100: `                    onSubmitWager(selectedPlayer, Math.min(Math.max(wager, 5), maxWager));`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L101: `                  }}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L102: `                  disabled={submitting || wager < 5 || wager > maxWager}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L103: `                  className="bg-[var(--jeopardy-gold)] text-[var(--header-bg)] px-8 py-3 rounded font-semibold text-lg hover:bg-[var(--je...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L104: `                >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L105: `                  Lock In Wager`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L106: `                </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L107: `              </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L108: `            </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L109: `          </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L110: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L111: `      </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L112: `    );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L113: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L114: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L115: `  // Clue display phase (wager already set)`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L116: `  const wageringPlayer = players.find((p) => p.order === wagerState.playerOrder);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L117: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L118: `  return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L119: `    <div className="fixed inset-0 bg-[var(--board-bg)] flex flex-col items-center justify-center z-50 p-8">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L120: `      <div className="text-center max-w-2xl w-full animate-fade-in">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L121: `        <div className="gold-glow text-sm font-semibold mb-2">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L122: `          DAILY DOUBLE — {wageringPlayer?.name} wagered $`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L123: `          {wagerState.wager.toLocaleString()}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L124: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L125: `        <p className="text-white text-2xl md:text-3xl font-light leading-relaxed mb-8 uppercase">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L126: `          {question}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L127: `        </p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L128: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L129: `        {!showAnswer && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L130: `          <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L131: `            onClick={() => setShowAnswer(true)}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L132: `            className="animate-fade-in bg-white/10 text-white px-6 py-3 rounded-lg text-lg hover:bg-white/20 transition-colors mb-8"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L133: `          >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L134: `            Show Answer`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L135: `          </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L136: `        )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L137: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L138: `        {showAnswer && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L139: `          <div className="animate-fade-in-up">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L140: `            <div className="bg-white/10 rounded-lg p-6 mb-8">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L141: `              <p className="gold-glow-strong text-xl font-semibold">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L142: `                {answer}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L143: `              </p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L144: `            </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L145: `            <div className="flex justify-center gap-4">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L146: `              <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L147: `                onClick={() => onScore(true)}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L148: `                className="bg-green-600 hover:bg-green-500 text-white px-8 py-3 rounded-lg text-lg font-semibold transition-colors"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L149: `              >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L150: `                Correct (+${wagerState.wager.toLocaleString()})`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L151: `              </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L152: `              <button`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L153: `                onClick={() => onScore(false)}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L154: `                className="bg-red-600 hover:bg-red-500 text-white px-8 py-3 rounded-lg text-lg font-semibold transition-colors"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L155: `              >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L156: `                Incorrect (-${wagerState.wager.toLocaleString()})`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L157: `              </button>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L158: `            </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L159: `          </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L160: `        )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L161: `      </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L162: `    </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L163: `  );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L164: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L165: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
