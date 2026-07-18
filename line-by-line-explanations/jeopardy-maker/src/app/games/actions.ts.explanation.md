# Line-by-Line Explanation: `jeopardy-maker\src\app\games\actions.ts`

Senior-dev teaching notes for every original line in this file.

Total source lines: 677

- L1: `"use server";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L2: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L3: `import { prisma } from "@/lib/prisma";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `import {`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L5: `  generateEditToken,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L6: `  setEditTokenCookie,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L7: `  canEditGame,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L8: `  getCurrentUser,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L9: `} from "@/lib/auth";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L10: `import { isAdminUser } from "@/lib/admin";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L11: `import {`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L12: `  GameMetaSchema,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L13: `  CategoryNameSchema,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L14: `  ClueSchema,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L15: `  FinalClueSchema,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L16: `  GameExportSchema,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L17: `} from "@/lib/validators";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L18: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L19: `// ─── Helpers ──────────────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L20: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L21: `type ActionResult<T = void> =`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L22: `  | { success: true; data: T }`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L23: `  | { success: false; error: string };`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L24: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L25: `const ROUND_1_VALUES = [200, 400, 600, 800, 1000];`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L26: `const ROUND_2_VALUES = [400, 800, 1200, 1600, 2000];`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L27: `const CATEGORY_COUNT = 6;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L28: `const CLUE_COUNT = 5;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L29: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L30: `function buildRoundData(`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L31: `  roundNumber: number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L32: `  values: number[]`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L33: `): {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L34: `  categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L35: `    name: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L36: `    order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L37: `    clues: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L38: `      order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L39: `      value: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L40: `      question: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L41: `      answer: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L42: `      dailyDouble: boolean;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L43: `    }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L44: `  }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L45: `} {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L46: `  const categories = Array.from({ length: CATEGORY_COUNT }, (_, catIdx) => ({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L47: `    name: \`Category ${catIdx + 1}\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L48: `    order: catIdx,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L49: `    clues: Array.from({ length: CLUE_COUNT }, (_, clueIdx) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L50: `      order: clueIdx + 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L51: `      value: values[clueIdx],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L52: `      question: "Question placeholder",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L53: `      answer: "Answer placeholder",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L54: `      dailyDouble: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L55: `    })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L56: `  }));`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L57: `  return { categories };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L58: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L59: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L60: `async function requireEditPermission(`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L61: `  gameId: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L62: `): Promise<{ allowed: true } | { allowed: false; error: string }> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L63: `  const allowed = await canEditGame(gameId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L64: `  if (!allowed) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L65: `    return { allowed: false, error: "You do not have permission to edit this game." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L66: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L67: `  return { allowed: true };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L68: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L69: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L70: `// ─── 1. createGame ───────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L71: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L72: `export async function createGame(options?: {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L73: `  sourceType?: "USER" | "OFFICIAL";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L74: `}): Promise<`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L75: `  ActionResult<{ gameId: string; editToken: string }>`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L76: `> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L77: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L78: `    const sourceType = options?.sourceType === "OFFICIAL" ? "OFFICIAL" : "USER";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L79: `    const isOfficialGame = sourceType === "OFFICIAL";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L80: `    const editToken = generateEditToken();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L81: `    const { categories } = buildRoundData(1, ROUND_1_VALUES);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L82: `    const user = await getCurrentUser();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L83: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L84: `    if (isOfficialGame) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L85: `      if (!user) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L86: `        return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L87: `          success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L88: `          error: "You must be logged in to create a prebuilt game.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L89: `        };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L90: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L91: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L92: `      if (!(await isAdminUser(user))) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L93: `        return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L94: `          success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L95: `          error: "Only admin accounts can create prebuilt games.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L96: `        };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L97: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L98: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L99: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L100: `    const game = await prisma.game.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L101: `      data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L102: `        title: isOfficialGame ? "Untitled Prebuilt Game" : "Untitled Game",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L103: `        editToken,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L104: `        ownerId: user?.id ?? null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L105: `        sourceType,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L106: `        ...(isOfficialGame`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L107: `          ? {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L108: `              visibility: "PUBLIC",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L109: `              officialVersion: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L110: `            }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L111: `          : {}),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L112: `        rounds: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L113: `          create: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L114: `            number: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L115: `            categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L116: `              create: categories.map((cat) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L117: `                name: cat.name,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L118: `                order: cat.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L119: `                clues: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L120: `                  create: cat.clues.map((clue) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L121: `                    order: clue.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L122: `                    value: clue.value,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L123: `                    question: clue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L124: `                    answer: clue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L125: `                    dailyDouble: clue.dailyDouble,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L126: `                  })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L127: `                },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L128: `              })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L129: `            },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L130: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L131: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L132: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L133: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L134: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L135: `    if (!isOfficialGame) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L136: `      await setEditTokenCookie(game.id, editToken);`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L137: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L138: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L139: `    return { success: true, data: { gameId: game.id, editToken } };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L140: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L141: `    console.error("createGame error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L142: `    return { success: false, error: "Failed to create game." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L143: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L144: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L145: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L146: `// ─── 2. updateGameMeta ──────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L147: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L148: `export async function updateGameMeta(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L149: `  gameId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L150: `  data: { title?: string; description?: string; visibility?: string }`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L151: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L152: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L153: `    const perm = await requireEditPermission(gameId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L154: `    if (!perm.allowed) return { success: false, error: perm.error };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L155: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L156: `    const parsed = GameMetaSchema.partial().safeParse(data);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L157: `    if (!parsed.success) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L158: `      return { success: false, error: parsed.error.issues[0]?.message ?? "Invalid input." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L159: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L160: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L161: `    await prisma.game.update({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L162: `      where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L163: `      data: parsed.data,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L164: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L165: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L166: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L167: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L168: `    console.error("updateGameMeta error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L169: `    return { success: false, error: "Failed to update game." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L170: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L171: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L172: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L173: `// ─── 3. updateCategory ─────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L174: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L175: `export async function updateCategory(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L176: `  categoryId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L177: `  name: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L178: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L179: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L180: `    const parsed = CategoryNameSchema.safeParse(name);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L181: `    if (!parsed.success) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L182: `      return { success: false, error: parsed.error.issues[0]?.message ?? "Invalid category name." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L183: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L184: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L185: `    // Look up game through category -> round -> game`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L186: `    const category = await prisma.category.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L187: `      where: { id: categoryId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L188: `      include: { round: { select: { gameId: true } } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L189: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L190: `    if (!category) return { success: false, error: "Category not found." };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L191: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L192: `    const perm = await requireEditPermission(category.round.gameId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L193: `    if (!perm.allowed) return { success: false, error: perm.error };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L194: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L195: `    await prisma.category.update({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L196: `      where: { id: categoryId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L197: `      data: { name: parsed.data },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L198: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L199: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L200: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L201: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L202: `    console.error("updateCategory error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L203: `    return { success: false, error: "Failed to update category." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L204: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L205: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L206: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L207: `// ─── 4. updateClue ──────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L208: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L209: `export async function updateClue(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L210: `  clueId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L211: `  data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L212: `    question?: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L213: `    answer?: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L214: `    value?: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L215: `    dailyDouble?: boolean;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L216: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L217: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L218: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L219: `    const parsed = ClueSchema.partial().safeParse(data);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L220: `    if (!parsed.success) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L221: `      return { success: false, error: parsed.error.issues[0]?.message ?? "Invalid clue data." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L222: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L223: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L224: `    // Look up game through clue -> category -> round -> game`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L225: `    const clue = await prisma.clue.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L226: `      where: { id: clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L227: `      include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L228: `        category: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L229: `          include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L230: `            round: { select: { id: true, gameId: true, number: true } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L231: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L232: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L233: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L234: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L235: `    if (!clue) return { success: false, error: "Clue not found." };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L236: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L237: `    const gameId = clue.category.round.gameId;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L238: `    const perm = await requireEditPermission(gameId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L239: `    if (!perm.allowed) return { success: false, error: perm.error };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L240: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L241: `    // Enforce daily double limits per round`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L242: `    if (parsed.data.dailyDouble === true) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L243: `      const roundNumber = clue.category.round.number;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L244: `      const maxDailyDoubles = roundNumber === 1 ? 1 : 2;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L245: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L246: `      const existingDailyDoubles = await prisma.clue.count({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L247: `        where: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L248: `          category: { roundId: clue.category.round.id },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L249: `          dailyDouble: true,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L250: `          id: { not: clueId }, // exclude the current clue`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L251: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L252: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L253: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L254: `      if (existingDailyDoubles >= maxDailyDoubles) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L255: `        return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L256: `          success: false,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L257: `          error: \`Round ${roundNumber} can have at most ${maxDailyDoubles} Daily Double${maxDailyDoubles > 1 ? "s" : ""}.\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L258: `        };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L259: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L260: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L261: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L262: `    await prisma.clue.update({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L263: `      where: { id: clueId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L264: `      data: parsed.data,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L265: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L266: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L267: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L268: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L269: `    console.error("updateClue error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L270: `    return { success: false, error: "Failed to update clue." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L271: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L272: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L273: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L274: `// ─── 5. toggleRound2 ───────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L275: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L276: `export async function toggleRound2(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L277: `  gameId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L278: `  enabled: boolean`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L279: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L280: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L281: `    const perm = await requireEditPermission(gameId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L282: `    if (!perm.allowed) return { success: false, error: perm.error };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L283: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L284: `    if (enabled) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L285: `      // Check if Round 2 already exists`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L286: `      const existingRound = await prisma.round.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L287: `        where: { gameId_number: { gameId, number: 2 } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L288: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L289: `      if (existingRound) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L290: `        return { success: false, error: "Round 2 already exists." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L291: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L292: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L293: `      const { categories } = buildRoundData(2, ROUND_2_VALUES);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L294: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L295: `      await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L296: `        await tx.round.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L297: `          data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L298: `            gameId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L299: `            number: 2,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L300: `            categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L301: `              create: categories.map((cat) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L302: `                name: cat.name,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L303: `                order: cat.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L304: `                clues: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L305: `                  create: cat.clues.map((clue) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L306: `                    order: clue.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L307: `                    value: clue.value,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L308: `                    question: clue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L309: `                    answer: clue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L310: `                    dailyDouble: clue.dailyDouble,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L311: `                  })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L312: `                },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L313: `              })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L314: `            },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L315: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L316: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L317: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L318: `    } else {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L319: `      // Delete Round 2 (cascade will handle categories and clues)`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L320: `      await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L321: `        const round2 = await tx.round.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L322: `          where: { gameId_number: { gameId, number: 2 } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L323: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L324: `        if (!round2) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L325: `          return; // Nothing to delete`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L326: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L327: `        await tx.round.delete({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L328: `          where: { id: round2.id },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L329: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L330: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L331: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L332: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L333: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L334: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L335: `    console.error("toggleRound2 error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L336: `    return { success: false, error: "Failed to toggle Round 2." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L337: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L338: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L339: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L340: `// ─── 6. upsertFinalClue ────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L341: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L342: `export async function upsertFinalClue(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L343: `  gameId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L344: `  data: { category: string; question: string; answer: string }`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L345: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L346: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L347: `    const perm = await requireEditPermission(gameId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L348: `    if (!perm.allowed) return { success: false, error: perm.error };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L349: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L350: `    const parsed = FinalClueSchema.safeParse(data);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L351: `    if (!parsed.success) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L352: `      return { success: false, error: parsed.error.issues[0]?.message ?? "Invalid final clue data." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L353: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L354: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L355: `    await prisma.finalClue.upsert({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L356: `      where: { gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L357: `      create: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L358: `        gameId,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L359: `        category: parsed.data.category,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L360: `        question: parsed.data.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L361: `        answer: parsed.data.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L362: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L363: `      update: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L364: `        category: parsed.data.category,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L365: `        question: parsed.data.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L366: `        answer: parsed.data.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L367: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L368: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L369: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L370: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L371: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L372: `    console.error("upsertFinalClue error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L373: `    return { success: false, error: "Failed to save final clue." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L374: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L375: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L376: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L377: `// ─── 7. deleteFinalClue ────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L378: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L379: `export async function deleteFinalClue(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L380: `  gameId: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L381: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L382: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L383: `    const perm = await requireEditPermission(gameId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L384: `    if (!perm.allowed) return { success: false, error: perm.error };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L385: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L386: `    await prisma.finalClue.deleteMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L387: `      where: { gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L388: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L389: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L390: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L391: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L392: `    console.error("deleteFinalClue error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L393: `    return { success: false, error: "Failed to delete final clue." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L394: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L395: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L396: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L397: `// ─── 8. copyGame ───────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L398: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L399: `export async function copyGame(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L400: `  gameId: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L401: `): Promise<ActionResult<{ gameId: string; editToken: string }>> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L402: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L403: `    // Fetch the full game structure`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L404: `    const sourceGame = await prisma.game.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L405: `      where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L406: `      include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L407: `        rounds: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L408: `          include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L409: `            categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L410: `              include: { clues: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L411: `              orderBy: { order: "asc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L412: `            },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L413: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L414: `          orderBy: { number: "asc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L415: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L416: `        finalClue: true,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L417: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L418: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L419: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L420: `    if (!sourceGame) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L421: `      return { success: false, error: "Game not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L422: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L423: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L424: `    const editToken = generateEditToken();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L425: `    const user = await getCurrentUser();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L426: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L427: `    const newGame = await prisma.$transaction(async (tx) => {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L428: `      const game = await tx.game.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L429: `        data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L430: `          title: \`${sourceGame.title} (Copy)\`,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L431: `          description: sourceGame.description,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L432: `          editToken,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L433: `          ownerId: user?.id ?? null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L434: `          sourceGameId: sourceGame.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L435: `          sourceType: "USER",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L436: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L437: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L438: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L439: `      for (const round of sourceGame.rounds) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L440: `        const newRound = await tx.round.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L441: `          data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L442: `            gameId: game.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L443: `            number: round.number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L444: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L445: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L446: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L447: `        for (const category of round.categories) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L448: `          const newCategory = await tx.category.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L449: `            data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L450: `              roundId: newRound.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L451: `              name: category.name,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L452: `              order: category.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L453: `            },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L454: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L455: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L456: `          await tx.clue.createMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L457: `            data: category.clues.map((clue) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L458: `              categoryId: newCategory.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L459: `              order: clue.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L460: `              value: clue.value,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L461: `              question: clue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L462: `              answer: clue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L463: `              dailyDouble: clue.dailyDouble,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L464: `            })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L465: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L466: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L467: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L468: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L469: `      if (sourceGame.finalClue) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L470: `        await tx.finalClue.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L471: `          data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L472: `            gameId: game.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L473: `            category: sourceGame.finalClue.category,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L474: `            question: sourceGame.finalClue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L475: `            answer: sourceGame.finalClue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L476: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L477: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L478: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L479: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L480: `      return game;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L481: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L482: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L483: `    await setEditTokenCookie(newGame.id, editToken);`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L484: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L485: `    return { success: true, data: { gameId: newGame.id, editToken } };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L486: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L487: `    console.error("copyGame error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L488: `    return { success: false, error: "Failed to copy game." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L489: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L490: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L491: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L492: `// ─── 9. deleteGame ─────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L493: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L494: `export async function deleteGame(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L495: `  gameId: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L496: `): Promise<ActionResult> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L497: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L498: `    const perm = await requireEditPermission(gameId);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L499: `    if (!perm.allowed) return { success: false, error: perm.error };`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L500: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L501: `    await prisma.game.delete({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L502: `      where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L503: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L504: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L505: `    return { success: true, data: undefined };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L506: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L507: `    console.error("deleteGame error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L508: `    return { success: false, error: "Failed to delete game." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L509: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L510: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L511: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L512: `// ─── 10. exportGame ────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L513: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L514: `export async function exportGame(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L515: `  gameId: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L516: `): Promise<ActionResult<ReturnType<typeof buildExportData>>> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L517: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L518: `    const game = await prisma.game.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L519: `      where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L520: `      include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L521: `        rounds: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L522: `          include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L523: `            categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L524: `              include: { clues: { orderBy: { order: "asc" } } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L525: `              orderBy: { order: "asc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L526: `            },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L527: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L528: `          orderBy: { number: "asc" },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L529: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L530: `        finalClue: true,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L531: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L532: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L533: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L534: `    if (!game) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L535: `      return { success: false, error: "Game not found." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L536: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L537: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L538: `    const exportData = buildExportData(game);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L539: `    return { success: true, data: exportData };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L540: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L541: `    console.error("exportGame error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L542: `    return { success: false, error: "Failed to export game." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L543: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L544: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L545: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L546: `function buildExportData(game: {`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L547: `  title: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L548: `  description: string | null;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L549: `  rounds: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L550: `    number: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L551: `    categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L552: `      name: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L553: `      order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L554: `      clues: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L555: `        order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L556: `        value: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L557: `        question: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L558: `        answer: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L559: `        dailyDouble: boolean;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L560: `      }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L561: `    }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L562: `  }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L563: `  finalClue: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L564: `    category: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L565: `    question: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L566: `    answer: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L567: `  } | null;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L568: `}) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L569: `  return {`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L570: `    version: 1 as const,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L571: `    title: game.title,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L572: `    ...(game.description ? { description: game.description } : {}),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L573: `    rounds: game.rounds.map((round) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L574: `      number: round.number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L575: `      categories: round.categories.map((cat) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L576: `        name: cat.name,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L577: `        order: cat.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L578: `        clues: cat.clues.map((clue) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L579: `          order: clue.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L580: `          value: clue.value,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L581: `          question: clue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L582: `          answer: clue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L583: `          dailyDouble: clue.dailyDouble,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L584: `        })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L585: `      })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L586: `    })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L587: `    ...(game.finalClue`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L588: `      ? {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L589: `          finalClue: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L590: `            category: game.finalClue.category,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L591: `            question: game.finalClue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L592: `            answer: game.finalClue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L593: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L594: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L595: `      : {}),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L596: `  };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L597: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L598: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L599: `// ─── 11. importGame ────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L600: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L601: `export async function importGame(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L602: `  json: unknown`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L603: `): Promise<ActionResult<{ gameId: string; editToken: string }>> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L604: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L605: `    const parsed = GameExportSchema.safeParse(json);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L606: `    if (!parsed.success) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L607: `      return { success: false, error: parsed.error.issues[0]?.message ?? "Invalid game data." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L608: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L609: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L610: `    const data = parsed.data;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L611: `    const editToken = generateEditToken();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L612: `    const user = await getCurrentUser();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L613: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L614: `    const game = await prisma.$transaction(async (tx) => {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L615: `      const newGame = await tx.game.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L616: `        data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L617: `          title: data.title,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L618: `          description: data.description,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L619: `          editToken,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L620: `          ownerId: user?.id ?? null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L621: `          sourceType: "USER",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L622: `        },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L623: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L624: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L625: `      for (const round of data.rounds) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L626: `        const newRound = await tx.round.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L627: `          data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L628: `            gameId: newGame.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L629: `            number: round.number,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L630: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L631: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L632: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L633: `        for (const category of round.categories) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L634: `          const newCategory = await tx.category.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L635: `            data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L636: `              roundId: newRound.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L637: `              name: category.name,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L638: `              order: category.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L639: `            },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L640: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L641: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L642: `          await tx.clue.createMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L643: `            data: category.clues.map((clue) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L644: `              categoryId: newCategory.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L645: `              order: clue.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L646: `              value: clue.value,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L647: `              question: clue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L648: `              answer: clue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L649: `              dailyDouble: clue.dailyDouble,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L650: `            })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L651: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L652: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L653: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L654: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L655: `      if (data.finalClue) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L656: `        await tx.finalClue.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L657: `          data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L658: `            gameId: newGame.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L659: `            category: data.finalClue.category,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L660: `            question: data.finalClue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L661: `            answer: data.finalClue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L662: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L663: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L664: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L665: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L666: `      return newGame;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L667: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L668: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L669: `    await setEditTokenCookie(game.id, editToken);`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L670: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L671: `    return { success: true, data: { gameId: game.id, editToken } };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L672: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L673: `    console.error("importGame error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L674: `    return { success: false, error: "Failed to import game." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L675: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L676: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L677: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
