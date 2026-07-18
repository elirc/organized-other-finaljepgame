# Line-by-Line Explanation: `jeopardy-maker\src\app\auth\actions.ts`

Senior-dev teaching notes for every original line in this file.

Total source lines: 122

- L1: `"use server";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L2: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L3: `import { cookies } from "next/headers";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `import { redirect } from "next/navigation";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L5: `import { prisma } from "@/lib/prisma";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L6: `import {`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L7: `  hashPassword,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L8: `  verifyPassword,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L9: `  createAuthSession,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L10: `  destroyAuthSession,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L11: `} from "@/lib/auth";`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L12: `import { LoginSchema, RegisterSchema } from "@/lib/validators";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L13: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L14: `type ActionResult<T = void> =`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L15: `  | { success: true; data: T }`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L16: `  | { success: false; error: string };`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L17: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L18: `// ─── Register ─────────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L19: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L20: `export async function register(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L21: `  data: { email: string; password: string; name?: string }`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L22: `): Promise<ActionResult<{ userId: string }>> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L23: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L24: `    const parsed = RegisterSchema.safeParse(data);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L25: `    if (!parsed.success) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L26: `      return { success: false, error: parsed.error.issues[0]?.message ?? "Invalid input." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L27: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L28: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L29: `    const existing = await prisma.user.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L30: `      where: { email: parsed.data.email },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L31: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L32: `    if (existing) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L33: `      return { success: false, error: "An account with this email already exists." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L34: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L35: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L36: `    const passwordHash = await hashPassword(parsed.data.password);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L37: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L38: `    const user = await prisma.user.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L39: `      data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L40: `        email: parsed.data.email,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L41: `        name: parsed.data.name || null,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L42: `        passwordHash,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L43: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L44: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L45: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L46: `    await createAuthSession(user.id);`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L47: `    await linkAnonymousGames(user.id);`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L48: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L49: `    return { success: true, data: { userId: user.id } };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L50: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L51: `    console.error("register error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L52: `    return { success: false, error: "Failed to create account." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L53: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L54: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L55: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L56: `// ─── Login ────────────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L57: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L58: `export async function login(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L59: `  data: { email: string; password: string }`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L60: `): Promise<ActionResult<{ userId: string }>> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L61: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L62: `    const parsed = LoginSchema.safeParse(data);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L63: `    if (!parsed.success) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L64: `      return { success: false, error: parsed.error.issues[0]?.message ?? "Invalid input." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L65: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L66: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L67: `    const user = await prisma.user.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L68: `      where: { email: parsed.data.email },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L69: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L70: `    if (!user) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L71: `      return { success: false, error: "Invalid email or password." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L72: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L73: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L74: `    const valid = await verifyPassword(parsed.data.password, user.passwordHash);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L75: `    if (!valid) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L76: `      return { success: false, error: "Invalid email or password." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L77: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L78: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L79: `    await createAuthSession(user.id);`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L80: `    await linkAnonymousGames(user.id);`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L81: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L82: `    return { success: true, data: { userId: user.id } };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L83: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L84: `    console.error("login error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L85: `    return { success: false, error: "Failed to log in." };`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L86: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L87: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L88: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L89: `// ─── Logout ───────────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L90: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L91: `export async function logout(): Promise<void> {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L92: `  await destroyAuthSession();`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L93: `  redirect("/");`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L94: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L95: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L96: `// ─── Link Anonymous Games ─────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L97: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L98: `async function linkAnonymousGames(userId: string): Promise<void> {`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L99: `  try {`
  Explanation: Starts a protected block where thrown errors can be handled predictably.
- L100: `    const cookieStore = await cookies();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L101: `    const allCookies = cookieStore.getAll();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L102: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L103: `    for (const cookie of allCookies) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L104: `      if (cookie.name.startsWith("edit_token_")) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L105: `        const gameId = cookie.name.replace("edit_token_", "");`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L106: `        const game = await prisma.game.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L107: `          where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L108: `          select: { editToken: true, ownerId: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L109: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L110: `        if (game && game.editToken === cookie.value && !game.ownerId) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L111: `          await prisma.game.update({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L112: `            where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L113: `            data: { ownerId: userId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L114: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L115: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L116: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L117: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L118: `  } catch (error) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L119: `    console.error("linkAnonymousGames error:", error);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L120: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L121: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L122: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
