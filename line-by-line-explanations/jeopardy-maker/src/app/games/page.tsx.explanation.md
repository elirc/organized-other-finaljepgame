# Line-by-Line Explanation: `jeopardy-maker\src\app\games\page.tsx`

Senior-dev teaching notes for every original line in this file.

Total source lines: 140

- L1: `import Link from "next/link";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L2: `import { prisma } from "@/lib/prisma";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L3: `import { getCurrentUser, getOwnedGameIds } from "@/lib/auth";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `import { isAdminUser } from "@/lib/admin";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L5: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L6: `type Tab = "my" | "official" | "public";`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L7: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L8: `interface Props {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L9: `  searchParams: Promise<{ tab?: string }>;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L10: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L11: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L12: `export default async function GamesPage({ searchParams }: Props) {`
  Explanation: Exports the module's primary API; consumers can import it without named braces.
- L13: `  const params = await searchParams;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L14: `  const activeTab = (params.tab as Tab) || "official";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L15: `  const user = await getCurrentUser();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L16: `  const isAdmin = await isAdminUser(user);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L17: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L18: `  let games: {`
  Explanation: Declares a mutable variable; use `let` only when reassignment is genuinely required.
- L19: `    id: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L20: `    title: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L21: `    description: string | null;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L22: `    visibility: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L23: `    sourceType: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L24: `    createdAt: Date;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L25: `    _count: { rounds: number; sessions: number };`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: `  }[] = [];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L28: `  if (activeTab === "my") {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L29: `    const ownedIds = await getOwnedGameIds();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L30: `    if (ownedIds.length > 0) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L31: `      games = await prisma.game.findMany({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L32: `        where: { id: { in: ownedIds } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L33: `        include: { _count: { select: { rounds: true, sessions: true } } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L34: `        orderBy: { updatedAt: "desc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L35: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L36: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L37: `  } else if (activeTab === "official") {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L38: `    games = await prisma.game.findMany({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L39: `      where: { sourceType: "OFFICIAL", visibility: "PUBLIC" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L40: `      include: { _count: { select: { rounds: true, sessions: true } } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L41: `      orderBy: { createdAt: "desc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L42: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L43: `  } else if (activeTab === "public") {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L44: `    games = await prisma.game.findMany({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L45: `      where: { visibility: "PUBLIC", sourceType: "USER" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L46: `      include: { _count: { select: { rounds: true, sessions: true } } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L47: `      orderBy: { createdAt: "desc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L48: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L49: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L50: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L51: `  const tabs: { key: Tab; label: string }[] = [`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L52: `    { key: "official", label: "Prebuilt Games" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L53: `    { key: "my", label: "My Games" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L54: `    { key: "public", label: "Public Games" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L55: `  ];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L56: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L57: `  return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L58: `    <div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L59: `      <div className="flex items-center justify-between mb-6">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L60: `        <h1 className="text-2xl font-bold text-white">Games</h1>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L61: `        {activeTab === "official" && isAdmin && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L62: `          <Link`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L63: `            href="/games/new?sourceType=OFFICIAL"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L64: `            className="bg-[var(--jeopardy-gold)] text-[var(--header-bg)] px-4 py-2 rounded text-sm font-semibold hover:bg-[var(--jeopardy...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L65: `          >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L66: `            Create Prebuilt Game`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L67: `          </Link>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L68: `        )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L69: `      </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L70: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L71: `      {/* Tab navigation */}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L72: `      <div className="flex gap-1 mb-6 bg-gray-800 rounded-lg p-1 w-fit">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L73: `        {tabs.map((tab) => (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L74: `          <Link`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L75: `            key={tab.key}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L76: `            href={\`/games?tab=${tab.key}\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L77: `            className={\`px-4 py-2 rounded text-sm font-medium transition-colors ${`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L78: `              activeTab === tab.key`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L79: `                ? "bg-[var(--jeopardy-gold)] text-[var(--header-bg)]"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L80: `                : "text-gray-400 hover:text-white"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L81: `            }\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L82: `          >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L83: `            {tab.label}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L84: `          </Link>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L85: `        ))}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L86: `      </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L87: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L88: `      {/* Game list */}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L89: `      {games.length === 0 ? (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L90: `        <div className="text-center py-16">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L91: `          <p className="text-gray-400 mb-4">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L92: `            {activeTab === "my"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L93: `              ? "You haven't created any games yet."`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L94: `              : activeTab === "official"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L95: `                ? "No prebuilt games available yet."`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L96: `                : "No public games available yet."}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L97: `          </p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L98: `          {activeTab === "my" && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L99: `            <Link`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L100: `              href="/games/new"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L101: `              className="bg-[var(--jeopardy-gold)] text-[var(--header-bg)] px-6 py-2 rounded font-semibold hover:bg-[var(--jeopardy-gold-...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L102: `            >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L103: `              Create Your First Game`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L104: `            </Link>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L105: `          )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L106: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L107: `      ) : (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L108: `        <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L109: `          {games.map((game) => (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L110: `            <Link`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L111: `              key={game.id}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L112: `              href={\`/games/${game.id}\`}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L113: `              className="bg-gray-800 rounded-lg p-5 hover:bg-gray-750 hover:ring-1 hover:ring-gray-600 transition-all"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L114: `            >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L115: `              <h3 className="text-white font-semibold mb-1 truncate">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L116: `                {game.title}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L117: `              </h3>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L118: `              {game.description && (`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L119: `                <p className="text-gray-400 text-sm mb-3 line-clamp-2">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L120: `                  {game.description}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L121: `                </p>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L122: `              )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L123: `              <div className="flex gap-3 text-xs text-gray-500">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L124: `                <span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L125: `                  {game._count.rounds} round{game._count.rounds !== 1 ? "s" : ""}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L126: `                </span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L127: `                <span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L128: `                  {game._count.sessions} session`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L129: `                  {game._count.sessions !== 1 ? "s" : ""}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L130: `                </span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L131: `                <span className="capitalize">{game.visibility.toLowerCase()}</span>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L132: `              </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L133: `            </Link>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L134: `          ))}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L135: `        </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L136: `      )}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L137: `    </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L138: `  );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L139: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L140: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
