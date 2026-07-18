# Line-by-Line Explanation: `jeopardy-maker\src\app\games\[id]\page.tsx`

Senior-dev teaching notes for every original line in this file.

Total source lines: 114

- L1: `import { notFound } from "next/navigation";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L2: `import Link from "next/link";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L3: `import { prisma } from "@/lib/prisma";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `import { canEditGame } from "@/lib/auth";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L5: `import GamePreviewActions from "./GamePreviewActions";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L6: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L7: `interface Props {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L8: `  params: Promise<{ id: string }>;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L9: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L10: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L11: `export default async function GamePreviewPage({ params }: Props) {`
  Explanation: Exports the module's primary API; consumers can import it without named braces.
- L12: `  const { id } = await params;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L13: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L14: `  const game = await prisma.game.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L15: `    where: { id },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L16: `    include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L17: `      rounds: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L18: `        include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L19: `          categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L20: `            include: { clues: { orderBy: { order: "asc" } } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L21: `            orderBy: { order: "asc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L22: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L23: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L24: `        orderBy: { number: "asc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L25: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: `      finalClue: true,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: `    },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L28: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L29: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L30: `  if (!game) notFound();`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L31: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L32: `  // Check visibility: PRIVATE games require edit permission`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L33: `  const hasEditPermission = await canEditGame(id);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L34: `  if (game.visibility === "PRIVATE" && !hasEditPermission) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L35: `    return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L36: `      <div className="text-center py-16">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L37: `        <h1 className="text-2xl text-red-400">Access Denied</h1>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L38: `        <p className="text-gray-400 mt-2">This game is private.</p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L39: `      </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L40: `    );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L41: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L42: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L43: `  return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L44: `    <div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L45: `      <div className="flex items-center justify-between mb-6">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L46: `        <div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L47: `          <h1 className="text-2xl font-bold text-white">{game.title}</h1>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L48: `          {game.description && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L49: `            <p className="text-gray-400 mt-1">{game.description}</p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L50: `          )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L51: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L52: `        <div className="flex items-center gap-3">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L53: `          {hasEditPermission && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L54: `            <Link`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L55: `              href={\`/games/${game.id}/edit\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L56: `              className="border border-gray-600 text-gray-300 px-4 py-2 rounded text-sm hover:border-gray-400 hover:text-white transition...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L57: `            >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L58: `              Edit`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L59: `            </Link>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L60: `          )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L61: `          <GamePreviewActions gameId={game.id} />`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L62: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L63: `      </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L64: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L65: `      {/* Read-only board preview */}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L66: `      {game.rounds.map((round) => (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L67: `        <div key={round.id} className="mb-6">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L68: `          <h3 className="text-md font-semibold text-white mb-3">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L69: `            Round {round.number}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L70: `          </h3>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L71: `          <div className="grid grid-cols-6 gap-1 bg-black rounded-lg overflow-hidden">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L72: `            {round.categories.map((cat) => (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L73: `              <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L74: `                key={cat.id}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L75: `                className="bg-[var(--board-bg)] p-3 text-center"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L76: `              >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L77: `                <span className="text-white text-xs font-bold uppercase">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L78: `                  {cat.name}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L79: `                </span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L80: `              </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L81: `            ))}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L82: `            {[1, 2, 3, 4, 5].map((order) =>`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L83: `              round.categories.map((cat) => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L84: `                const clue = cat.clues.find((c) => c.order === order);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L85: `                return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L86: `                  <div`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L87: `                    key={\`${cat.id}-${order}\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L88: `                    className="bg-[var(--clue-bg)] p-3 text-center"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L89: `                  >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L90: `                    <span className="text-[var(--jeopardy-gold)] font-bold text-sm">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L91: `                      {clue ? \`$${clue.value}\` : ""}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L92: `                    </span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L93: `                  </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L94: `                );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L95: `              })`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L96: `            )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L97: `          </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L98: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L99: `      ))}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L100: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L101: `      {game.finalClue && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L102: `        <div className="bg-gray-800 rounded-lg p-4 mb-6">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L103: `          <h3 className="text-md font-semibold text-white mb-1">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L104: `            Final Jeopardy`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L105: `          </h3>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L106: `          <p className="text-gray-400 text-sm">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L107: `            Category: {game.finalClue.category}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L108: `          </p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L109: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L110: `      )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L111: `    </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L112: `  );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L113: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L114: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
