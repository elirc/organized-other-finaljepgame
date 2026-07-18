# Line-by-Line Explanation: `jeopardy-maker\src\app\play\actions.ts`

Senior-dev teaching notes for every original line in this file.

Total source lines: 899

- L1: `"use server";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L2: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L3: `import { prisma } from "@/lib/prisma";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `import { PlayersSchema } from "@/lib/validators";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L5: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L6: `// ─── Types ──────────────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L7: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L8: `type ActionResult<T = void> =`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L9: `  | { success: true; data: T }`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L10: `  | { success: false; error: string };`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L11: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L12: `interface DailyDoubleState {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L13: `  clueId: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L14: `  playerOrder: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L15: `  wager: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L16: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L17: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L18: `interface FinalWagerState {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L19: `  wagers: { playerOrder: number; wager: number }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L20: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L21: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L22: `// ─── Helpers ────────────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L23: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L24: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L25: ` * Shared optimistic concurrency helper. Performs an updateMany on SessionState`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: ` * that only matches if \`version\` equals \`expectedVersion\`, and atomically`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: ` * increments the version. Throws on version conflict (0 rows updated).`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L28: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L29: `async function updateSessionStateOptimistic(`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L30: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L31: `  expectedVersion: number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L32: `  updates: Record<string, unknown>,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L33: `  tx: Parameters<Parameters<typeof prisma.$transaction>[0]>[0] = prisma`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L34: `) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L35: `  const result = await tx.sessionState.updateMany({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L36: `    where: { sessionId, version: expectedVersion },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L37: `    data: { ...updates, version: expectedVersion + 1 },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L38: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L39: `  if (result.count === 0) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L40: `    throw new Error(`
  Explanation: Raises an error intentionally; throw meaningful errors so callers can react correctly.
- L41: `      "Version conflict: the session was modified by another request. Please reload and try again."`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L42: `    );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L43: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L44: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L45: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L46: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L47: ` * Gets the next monotonic sequence number for ActionLog entries in a session.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L48: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L49: `async function getNextSequence(`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L50: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L51: `  tx: Parameters<Parameters<typeof prisma.$transaction>[0]>[0] = prisma`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L52: `): Promise<number> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L53: `  const last = await tx.actionLog.findFirst({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L54: `    where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L55: `    orderBy: { sequence: "desc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L56: `    select: { sequence: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L57: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L58: `  return (last?.sequence ?? -1) + 1;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L59: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L60: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L61: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L62: ` * Gets the highest clue value on the current round's board for a session.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L63: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L64: `async function getHighestBoardValue(`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L65: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L66: `  roundNumber: number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L67: `  tx: Parameters<Parameters<typeof prisma.$transaction>[0]>[0] = prisma`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L68: `): Promise<number> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L69: `  const session = await tx.session.findUniqueOrThrow({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L70: `    where: { id: sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L71: `    select: { gameId: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L72: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L73: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L74: `  const round = await tx.round.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L75: `    where: { gameId_number: { gameId: session.gameId, number: roundNumber } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L76: `    select: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L77: `      categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L78: `        select: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L79: `          clues: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L80: `            select: { value: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L81: `            orderBy: { value: "desc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L82: `            take: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L83: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L84: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L85: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L86: `    },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L87: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L88: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L89: `  if (!round) return 0;`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L90: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L91: `  let highest = 0;`
  Explanation: Declares a mutable variable; use `let` only when reassignment is genuinely required.
- L92: `  for (const cat of round.categories) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L93: `    for (const clue of cat.clues) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L94: `      if (clue.value > highest) highest = clue.value;`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L95: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L96: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L97: `  return highest;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L98: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L99: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L100: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L101: ` * Derives player scores from ActionLog entries (for verification).`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L102: ` * Returns a map of playerOrder -> total score.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L103: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L104: `async function getPlayerScores(`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L105: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L106: `  tx: Parameters<Parameters<typeof prisma.$transaction>[0]>[0] = prisma`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L107: `): Promise<Map<number, number>> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L108: `  const actions = await tx.actionLog.findMany({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L109: `    where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L110: `    select: { playerOrder: true, delta: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L111: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L112: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L113: `  const scores = new Map<number, number>();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L114: `  for (const action of actions) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L115: `    scores.set(`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L116: `      action.playerOrder,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L117: `      (scores.get(action.playerOrder) ?? 0) + action.delta`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L118: `    );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L119: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L120: `  return scores;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L121: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L122: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L123: `// ─── Server Actions ─────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L124: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L125: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L126: ` * Creates a new play session from an existing game.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L127: ` * Initializes SessionState with roundNumber=1, status=BOARD, version=0.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L128: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L129: `export async function createSessionFromGame(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L130: `  gameId: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L131: `): Promise<ActionResult<{ sessionId: string }>> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L132: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L133: `    const game = await prisma.game.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L134: `      where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L135: `      select: { id: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L136: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L137: `    if (!game) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L138: `      return { success: false, error: "Game not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L139: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L140: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L141: `    const session = await prisma.session.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L142: `      data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L143: `        gameId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L144: `        state: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L145: `          create: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L146: `            roundNumber: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L147: `            status: "BOARD",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L148: `            version: 0,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L149: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L150: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L151: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L152: `      select: { id: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L153: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L154: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L155: `    return { success: true, data: { sessionId: session.id } };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L156: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L157: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L158: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L159: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L160: `        error instanceof Error ? error.message : "Failed to create session.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L161: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L162: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L163: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L164: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L165: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L166: ` * Sets the players for a session. Validates with PlayersSchema.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L167: ` * Deletes existing players and creates new ones in a transaction.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L168: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L169: `export async function setSessionPlayers(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L170: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L171: `  players: { name: string; order: number }[]`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L172: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L173: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L174: `    const parsed = PlayersSchema.safeParse(players);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L175: `    if (!parsed.success) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L176: `      return { success: false, error: "Invalid players data: " + parsed.error.message };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L177: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L178: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L179: `    const session = await prisma.session.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L180: `      where: { id: sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L181: `      select: { id: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L182: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L183: `    if (!session) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L184: `      return { success: false, error: "Session not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L185: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L186: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L187: `    await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L188: `      await tx.sessionPlayer.deleteMany({ where: { sessionId } });`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L189: `      await tx.sessionPlayer.createMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L190: `        data: parsed.data.map((p) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L191: `          sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L192: `          name: p.name,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L193: `          order: p.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L194: `          score: 0,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L195: `        })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L196: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L197: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L198: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L199: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L200: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L201: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L202: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L203: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L204: `        error instanceof Error ? error.message : "Failed to set players.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L205: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L206: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L207: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L208: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L209: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L210: ` * Selects a clue on the board. Sets activeClueId on state.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L211: ` * If the clue is a daily double, sets status to DAILY_DOUBLE; otherwise CLUE_OPEN.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L212: ` * Uses optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L213: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L214: `export async function selectClue(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L215: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L216: `  clueId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L217: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L218: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L219: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L220: `    const clue = await prisma.clue.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L221: `      where: { id: clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L222: `      select: { id: true, dailyDouble: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L223: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L224: `    if (!clue) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L225: `      return { success: false, error: "Clue not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L226: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L227: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L228: `    const newStatus = clue.dailyDouble ? "DAILY_DOUBLE" : "CLUE_OPEN";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L229: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L230: `    await updateSessionStateOptimistic(sessionId, version, {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L231: `      activeClueId: clueId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L232: `      status: newStatus,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L233: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L234: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L235: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L236: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L237: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L238: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L239: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L240: `        error instanceof Error ? error.message : "Failed to select clue.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L241: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L242: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L243: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L244: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L245: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L246: ` * Scores a regular clue for a player. Creates an ActionLog entry, updates`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L247: ` * cached SessionPlayer.score, marks the clue as revealed, and resets state.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L248: ` * All in a transaction with optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L249: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L250: `export async function scoreClue(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L251: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L252: `  clueId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L253: `  playerOrder: number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L254: `  correct: boolean,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L255: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L256: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L257: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L258: `    const clue = await prisma.clue.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L259: `      where: { id: clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L260: `      select: { value: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L261: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L262: `    if (!clue) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L263: `      return { success: false, error: "Clue not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L264: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L265: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L266: `    const delta = correct ? clue.value : -clue.value;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L267: `    const type = correct ? "CLUE_CORRECT" : "CLUE_INCORRECT";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L268: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L269: `    await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L270: `      // Optimistic concurrency check`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L271: `      await updateSessionStateOptimistic(`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L272: `        sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L273: `        version,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L274: `        {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L275: `          activeClueId: null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L276: `          status: "BOARD",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L277: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L278: `        tx`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L279: `      );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L280: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L281: `      // Create action log entry`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L282: `      const sequence = await getNextSequence(sessionId, tx);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L283: `      await tx.actionLog.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L284: `        data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L285: `          sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L286: `          sequence,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L287: `          type,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L288: `          playerOrder,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L289: `          delta,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L290: `          clueId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L291: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L292: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L293: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L294: `      // Update cached player score`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L295: `      await tx.sessionPlayer.updateMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L296: `        where: { sessionId, order: playerOrder },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L297: `        data: { score: { increment: delta } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L298: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L299: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L300: `      // Mark clue as revealed (upsert to avoid duplicates)`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L301: `      await tx.revealedClue.upsert({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L302: `        where: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L303: `          sessionId_clueId: { sessionId, clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L304: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L305: `        create: { sessionId, clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L306: `        update: {},`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L307: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L308: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L309: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L310: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L311: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L312: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L313: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L314: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L315: `        error instanceof Error ? error.message : "Failed to score clue.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L316: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L317: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L318: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L319: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L320: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L321: ` * Closes a clue without scoring (e.g. time ran out, no one buzzed in).`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L322: ` * Clears activeClueId, sets status to BOARD, marks clue as revealed.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L323: ` * Uses optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L324: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L325: `export async function closeClue(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L326: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L327: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L328: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L329: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L330: `    // Read current state to get the activeClueId before clearing it`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L331: `    const state = await prisma.sessionState.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L332: `      where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L333: `      select: { activeClueId: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L334: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L335: `    if (!state || !state.activeClueId) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L336: `      return { success: false, error: "No active clue to close." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L337: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L338: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L339: `    const clueId = state.activeClueId;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L340: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L341: `    await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L342: `      await updateSessionStateOptimistic(`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L343: `        sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L344: `        version,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L345: `        {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L346: `          activeClueId: null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L347: `          status: "BOARD",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L348: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L349: `        tx`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L350: `      );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L351: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L352: `      // Mark clue as revealed`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L353: `      await tx.revealedClue.upsert({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L354: `        where: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L355: `          sessionId_clueId: { sessionId, clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L356: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L357: `        create: { sessionId, clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L358: `        update: {},`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L359: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L360: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L361: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L362: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L363: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L364: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L365: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L366: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L367: `        error instanceof Error ? error.message : "Failed to close clue.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L368: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L369: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L370: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L371: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L372: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L373: ` * Starts a daily double by validating the wager and storing DD state.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L374: ` * Wager must be min $5, max = max(playerScore, highestBoardValue).`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L375: ` * Keeps status at DAILY_DOUBLE. Uses optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L376: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L377: `export async function startDailyDouble(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L378: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L379: `  clueId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L380: `  playerOrder: number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L381: `  wager: number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L382: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L383: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L384: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L385: `    // Get player's current score`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L386: `    const player = await prisma.sessionPlayer.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L387: `      where: { sessionId_order: { sessionId, order: playerOrder } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L388: `      select: { score: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L389: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L390: `    if (!player) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L391: `      return { success: false, error: "Player not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L392: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L393: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L394: `    // Get session state for round number`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L395: `    const state = await prisma.sessionState.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L396: `      where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L397: `      select: { roundNumber: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L398: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L399: `    if (!state) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L400: `      return { success: false, error: "Session state not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L401: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L402: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L403: `    // Calculate max wager`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L404: `    const highestValue = await getHighestBoardValue(`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L405: `      sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L406: `      state.roundNumber`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L407: `    );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L408: `    const maxWager = Math.max(player.score, highestValue);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L409: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L410: `    // Validate wager`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L411: `    if (wager < 5) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L412: `      return { success: false, error: "Wager must be at least $5." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L413: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L414: `    if (wager > maxWager) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L415: `      return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L416: `        success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L417: `        error: \`Wager cannot exceed $${maxWager}.\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L418: `      };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L419: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L420: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L421: `    const ddState: DailyDoubleState = { clueId, playerOrder, wager };`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L422: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L423: `    await updateSessionStateOptimistic(sessionId, version, {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L424: `      dailyDoubleJson: JSON.stringify(ddState),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L425: `      status: "DAILY_DOUBLE",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L426: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L427: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L428: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L429: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L430: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L431: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L432: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L433: `        error instanceof Error`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L434: `          ? error.message`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L435: `          : "Failed to start daily double.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L436: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L437: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L438: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L439: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L440: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L441: ` * Scores a daily double. Reads DD state from dailyDoubleJson, creates`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L442: ` * ActionLog entry, updates cached score, marks clue as revealed, clears`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L443: ` * DD state, and sets status to BOARD. Transaction + optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L444: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L445: `export async function scoreDailyDouble(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L446: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L447: `  correct: boolean,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L448: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L449: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L450: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L451: `    // Read the DD state`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L452: `    const state = await prisma.sessionState.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L453: `      where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L454: `      select: { dailyDoubleJson: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L455: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L456: `    if (!state) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L457: `      return { success: false, error: "Session state not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L458: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L459: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L460: `    let ddState: DailyDoubleState;`
  Explanation: Declares a mutable variable; use `let` only when reassignment is genuinely required.
- L461: `    try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L462: `      ddState = JSON.parse(state.dailyDoubleJson) as DailyDoubleState;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L463: `    } catch {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L464: `      return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L465: `        success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L466: `        error: "Invalid daily double state.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L467: `      };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L468: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L469: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L470: `    if (!ddState.clueId || ddState.wager === undefined) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L471: `      return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L472: `        success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L473: `        error: "Daily double has not been started.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L474: `      };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L475: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L476: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L477: `    const delta = correct ? ddState.wager : -ddState.wager;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L478: `    const type = correct ? "DAILY_DOUBLE_CORRECT" : "DAILY_DOUBLE_INCORRECT";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L479: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L480: `    await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L481: `      // Optimistic concurrency check + reset state`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L482: `      await updateSessionStateOptimistic(`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L483: `        sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L484: `        version,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L485: `        {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L486: `          activeClueId: null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L487: `          dailyDoubleJson: "{}",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L488: `          status: "BOARD",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L489: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L490: `        tx`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L491: `      );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L492: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L493: `      // Create action log entry`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L494: `      const sequence = await getNextSequence(sessionId, tx);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L495: `      await tx.actionLog.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L496: `        data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L497: `          sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L498: `          sequence,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L499: `          type,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L500: `          playerOrder: ddState.playerOrder,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L501: `          delta,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L502: `          clueId: ddState.clueId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L503: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L504: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L505: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L506: `      // Update cached player score`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L507: `      await tx.sessionPlayer.updateMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L508: `        where: { sessionId, order: ddState.playerOrder },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L509: `        data: { score: { increment: delta } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L510: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L511: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L512: `      // Mark clue as revealed`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L513: `      await tx.revealedClue.upsert({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L514: `        where: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L515: `          sessionId_clueId: { sessionId, clueId: ddState.clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L516: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L517: `        create: { sessionId, clueId: ddState.clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L518: `        update: {},`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L519: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L520: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L521: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L522: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L523: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L524: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L525: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L526: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L527: `        error instanceof Error`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L528: `          ? error.message`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L529: `          : "Failed to score daily double.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L530: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L531: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L532: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L533: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L534: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L535: ` * Advances to the next round. Increments roundNumber, resets status to BOARD.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L536: ` * Uses optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L537: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L538: `export async function nextRound(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L539: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L540: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L541: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L542: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L543: `    const state = await prisma.sessionState.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L544: `      where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L545: `      select: { roundNumber: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L546: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L547: `    if (!state) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L548: `      return { success: false, error: "Session state not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L549: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L550: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L551: `    await updateSessionStateOptimistic(sessionId, version, {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L552: `      roundNumber: state.roundNumber + 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L553: `      status: "BOARD",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L554: `      activeClueId: null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L555: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L556: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L557: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L558: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L559: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L560: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L561: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L562: `        error instanceof Error ? error.message : "Failed to advance round.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L563: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L564: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L565: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L566: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L567: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L568: ` * Starts Final Jeopardy. Sets status to FINAL_WAGER, roundNumber to 3.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L569: ` * Uses optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L570: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L571: `export async function startFinal(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L572: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L573: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L574: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L575: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L576: `    await updateSessionStateOptimistic(sessionId, version, {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L577: `      roundNumber: 3,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L578: `      status: "FINAL_WAGER",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L579: `      activeClueId: null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L580: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L581: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L582: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L583: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L584: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L585: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L586: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L587: `        error instanceof Error`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L588: `          ? error.message`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L589: `          : "Failed to start final jeopardy.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L590: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L591: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L592: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L593: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L594: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L595: ` * Sets final jeopardy wagers for all players. Validates each wager`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L596: ` * (min 0, max = player's current score; players with score <= 0 must wager 0).`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L597: ` * Sets status to FINAL_ANSWER. Stores wagers in dailyDoubleJson (reused field).`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L598: ` * Uses optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L599: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L600: `export async function setFinalWagers(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L601: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L602: `  wagers: { playerOrder: number; wager: number }[],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L603: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L604: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L605: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L606: `    // Load all players for validation`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L607: `    const players = await prisma.sessionPlayer.findMany({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L608: `      where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L609: `      select: { order: true, score: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L610: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L611: `    if (players.length === 0) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L612: `      return { success: false, error: "No players found in session." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L613: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L614: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L615: `    const playerMap = new Map(players.map((p) => [p.order, p]));`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L616: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L617: `    // Validate each wager`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L618: `    for (const w of wagers) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L619: `      const player = playerMap.get(w.playerOrder);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L620: `      if (!player) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L621: `        return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L622: `          success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L623: `          error: \`Player with order ${w.playerOrder} not found.\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L624: `        };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L625: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L626: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L627: `      if (player.score <= 0) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L628: `        if (w.wager !== 0) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L629: `          return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L630: `            success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L631: `            error: \`Player ${w.playerOrder} has a score of $${player.score} and must wager $0.\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L632: `          };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L633: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L634: `      } else {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L635: `        if (w.wager < 0) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L636: `          return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L637: `            success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L638: `            error: \`Wager cannot be negative.\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L639: `          };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L640: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L641: `        if (w.wager > player.score) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L642: `          return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L643: `            success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L644: `            error: \`Player ${w.playerOrder} cannot wager more than their score of $${player.score}.\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L645: `          };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L646: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L647: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L648: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L649: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L650: `    const finalState: FinalWagerState = { wagers };`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L651: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L652: `    await updateSessionStateOptimistic(sessionId, version, {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L653: `      status: "FINAL_ANSWER",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L654: `      dailyDoubleJson: JSON.stringify(finalState),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L655: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L656: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L657: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L658: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L659: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L660: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L661: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L662: `        error instanceof Error`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L663: `          ? error.message`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L664: `          : "Failed to set final wagers.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L665: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L666: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L667: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L668: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L669: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L670: ` * Applies final jeopardy results. Reads wagers from dailyDoubleJson, creates`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L671: ` * ActionLog entries for each player (FINAL_CORRECT/FINAL_INCORRECT), updates`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L672: ` * cached scores, and sets status to COMPLETE. Transaction + optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L673: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L674: `export async function applyFinalResults(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L675: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L676: `  results: { playerOrder: number; correct: boolean }[],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L677: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L678: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L679: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L680: `    // Read wagers from state`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L681: `    const state = await prisma.sessionState.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L682: `      where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L683: `      select: { dailyDoubleJson: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L684: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L685: `    if (!state) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L686: `      return { success: false, error: "Session state not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L687: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L688: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L689: `    let finalState: FinalWagerState;`
  Explanation: Declares a mutable variable; use `let` only when reassignment is genuinely required.
- L690: `    try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L691: `      finalState = JSON.parse(state.dailyDoubleJson) as FinalWagerState;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L692: `    } catch {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L693: `      return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L694: `        success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L695: `        error: "Invalid final wager state.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L696: `      };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L697: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L698: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L699: `    if (!finalState.wagers || finalState.wagers.length === 0) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L700: `      return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L701: `        success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L702: `        error: "Final wagers have not been set.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L703: `      };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L704: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L705: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L706: `    // Build a wager lookup by playerOrder`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L707: `    const wagerMap = new Map(`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L708: `      finalState.wagers.map((w) => [w.playerOrder, w.wager])`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L709: `    );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L710: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L711: `    await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L712: `      // Optimistic concurrency check + set status to COMPLETE`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L713: `      await updateSessionStateOptimistic(`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L714: `        sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L715: `        version,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L716: `        {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L717: `          status: "COMPLETE",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L718: `          dailyDoubleJson: "{}",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L719: `          activeClueId: null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L720: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L721: `        tx`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L722: `      );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L723: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L724: `      // Get the next starting sequence`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L725: `      let sequence = await getNextSequence(sessionId, tx);`
  Explanation: Declares a mutable variable; use `let` only when reassignment is genuinely required.
- L726: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L727: `      for (const result of results) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L728: `        const wager = wagerMap.get(result.playerOrder) ?? 0;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L729: `        const delta = result.correct ? wager : -wager;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L730: `        const type = result.correct ? "FINAL_CORRECT" : "FINAL_INCORRECT";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L731: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L732: `        // Create action log entry (clueId is null for final jeopardy)`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L733: `        await tx.actionLog.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L734: `          data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L735: `            sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L736: `            sequence,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L737: `            type,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L738: `            playerOrder: result.playerOrder,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L739: `            delta,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L740: `            clueId: null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L741: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L742: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L743: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L744: `        // Update cached player score`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L745: `        await tx.sessionPlayer.updateMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L746: `          where: { sessionId, order: result.playerOrder },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L747: `          data: { score: { increment: delta } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L748: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L749: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L750: `        sequence++;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L751: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L752: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L753: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L754: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L755: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L756: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L757: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L758: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L759: `        error instanceof Error`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L760: `          ? error.message`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L761: `          : "Failed to apply final results.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L762: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L763: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L764: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L765: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L766: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L767: ` * Ends the game immediately. Sets status to COMPLETE.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L768: ` * Uses optimistic concurrency.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L769: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L770: `export async function endGame(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L771: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L772: `  version: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L773: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L774: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L775: `    await updateSessionStateOptimistic(sessionId, version, {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L776: `      status: "COMPLETE",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L777: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L778: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L779: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L780: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L781: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L782: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L783: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L784: `        error instanceof Error ? error.message : "Failed to end game.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L785: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L786: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L787: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L788: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L789: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L790: ` * Undoes the last ActionLog entry. Reverses the cached score on the`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L791: ` * SessionPlayer. Returns the undone action for UI feedback.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L792: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L793: `export async function undoLastAction(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L794: `  sessionId: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L795: `): Promise<`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L796: `  ActionResult<{`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L797: `    type: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L798: `    playerOrder: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L799: `    delta: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L800: `    clueId: string | null;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L801: `  }>`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L802: `> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L803: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L804: `    const result = await prisma.$transaction(async (tx) => {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L805: `      // Find the last action log entry`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L806: `      const lastAction = await tx.actionLog.findFirst({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L807: `        where: { sessionId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L808: `        orderBy: { sequence: "desc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L809: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L810: `      if (!lastAction) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L811: `        throw new Error("No actions to undo.");`
  Explanation: Raises an error intentionally; throw meaningful errors so callers can react correctly.
- L812: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L813: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L814: `      // Delete the action log entry`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L815: `      await tx.actionLog.delete({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L816: `        where: { id: lastAction.id },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L817: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L818: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L819: `      // Reverse the cached score on the player`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L820: `      await tx.sessionPlayer.updateMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L821: `        where: { sessionId, order: lastAction.playerOrder },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L822: `        data: { score: { increment: -lastAction.delta } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L823: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L824: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L825: `      return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L826: `        type: lastAction.type,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L827: `        playerOrder: lastAction.playerOrder,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L828: `        delta: lastAction.delta,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L829: `        clueId: lastAction.clueId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L830: `      };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L831: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L832: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L833: `    return { success: true, data: result };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L834: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L835: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L836: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L837: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L838: `        error instanceof Error`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L839: `          ? error.message`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L840: `          : "Failed to undo last action.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L841: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L842: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L843: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L844: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L845: `/**`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L846: ` * Manually adjusts a player's score by a given delta (e.g. +100 or -100).`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L847: ` * Creates an ActionLog entry for undo support.`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L848: ` */`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L849: `export async function adjustScore(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L850: `  sessionId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L851: `  playerOrder: number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L852: `  delta: number`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L853: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L854: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L855: `    if (delta === 0) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L856: `      return { success: false, error: "Delta must be non-zero." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L857: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L858: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L859: `    const player = await prisma.sessionPlayer.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L860: `      where: { sessionId_order: { sessionId, order: playerOrder } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L861: `      select: { order: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L862: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L863: `    if (!player) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L864: `      return { success: false, error: "Player not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L865: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L866: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L867: `    await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L868: `      const sequence = await getNextSequence(sessionId, tx);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L869: `      await tx.actionLog.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L870: `        data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L871: `          sessionId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L872: `          sequence,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L873: `          type: delta > 0 ? "MANUAL_ADD" : "MANUAL_SUBTRACT",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L874: `          playerOrder,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L875: `          delta,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L876: `          clueId: null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L877: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L878: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L879: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L880: `      await tx.sessionPlayer.updateMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L881: `        where: { sessionId, order: playerOrder },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L882: `        data: { score: { increment: delta } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L883: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L884: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L885: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L886: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L887: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L888: `    return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L889: `      success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L890: `      error:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L891: `        error instanceof Error ? error.message : "Failed to adjust score.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L892: `    };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L893: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L894: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L895: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L896: `// ─── Exported helpers (for use in other server code if needed) ──`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L897: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L898: `export { getNextSequence, getHighestBoardValue, getPlayerScores };`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L899: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
