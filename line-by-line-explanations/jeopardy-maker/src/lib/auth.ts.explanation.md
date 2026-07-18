# Line-by-Line Explanation: `jeopardy-maker\src\lib\auth.ts`

Senior-dev teaching notes for every original line in this file.

Total source lines: 178

- L1: `import { cookies } from "next/headers";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L2: `import { randomBytes, scrypt, timingSafeEqual } from "crypto";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L3: `import { prisma } from "./prisma";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L5: `// ─── Constants ─────────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L6: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L7: `const AUTH_SESSION_COOKIE = "auth_session";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L8: `const SESSION_MAX_AGE_MS = 30 * 24 * 60 * 60 * 1000; // 30 days`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L9: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L10: `// ─── Password Hashing (scrypt - built into Node.js) ───────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L11: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L12: `export async function hashPassword(password: string): Promise<string> {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L13: `  const salt = randomBytes(16).toString("hex");`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L14: `  const hash = await new Promise<string>((resolve, reject) => {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L15: `    scrypt(password, salt, 64, (err, derivedKey) => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L16: `      if (err) reject(err);`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L17: `      else resolve(derivedKey.toString("hex"));`
  Explanation: Defines the alternate branch for the previous condition; keep nesting shallow to reduce complexity.
- L18: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L19: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L20: `  return \`${salt}:${hash}\`;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L21: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L22: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L23: `export async function verifyPassword(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L24: `  password: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L25: `  storedHash: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: `): Promise<boolean> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L27: `  const [salt, hash] = storedHash.split(":");`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L28: `  if (!salt || !hash) return false;`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L29: `  const derivedKey = await new Promise<Buffer>((resolve, reject) => {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L30: `    scrypt(password, salt, 64, (err, derivedKey) => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L31: `      if (err) reject(err);`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L32: `      else resolve(derivedKey);`
  Explanation: Defines the alternate branch for the previous condition; keep nesting shallow to reduce complexity.
- L33: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L34: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L35: `  const storedBuffer = Buffer.from(hash, "hex");`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L36: `  return timingSafeEqual(derivedKey, storedBuffer);`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L37: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L38: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L39: `// ─── Auth Session Management ──────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L40: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L41: `function generateSessionToken(): string {`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L42: `  return randomBytes(32).toString("hex");`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L43: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L44: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L45: `export async function createAuthSession(userId: string): Promise<void> {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L46: `  const token = generateSessionToken();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L47: `  const expiresAt = new Date(Date.now() + SESSION_MAX_AGE_MS);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L48: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L49: `  await prisma.authSession.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L50: `    data: { userId, token, expiresAt },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L51: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L52: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L53: `  const cookieStore = await cookies();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L54: `  cookieStore.set(AUTH_SESSION_COOKIE, token, {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L55: `    httpOnly: true,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L56: `    secure: process.env.NODE_ENV === "production",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L57: `    sameSite: "lax",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L58: `    maxAge: Math.floor(SESSION_MAX_AGE_MS / 1000),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L59: `    path: "/",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L60: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L61: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L62: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L63: `export async function getCurrentUser(): Promise<{`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L64: `  id: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L65: `  email: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L66: `  name: string | null;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L67: `} | null> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L68: `  const cookieStore = await cookies();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L69: `  const token = cookieStore.get(AUTH_SESSION_COOKIE)?.value;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L70: `  if (!token) return null;`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L71: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L72: `  const session = await prisma.authSession.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L73: `    where: { token },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L74: `    include: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L75: `      user: { select: { id: true, email: true, name: true } },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L76: `    },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L77: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L78: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L79: `  if (!session) return null;`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L80: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L81: `  if (session.expiresAt < new Date()) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L82: `    await prisma.authSession.delete({ where: { id: session.id } });`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L83: `    return null;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L84: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L85: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L86: `  return session.user;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L87: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L88: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L89: `export async function destroyAuthSession(): Promise<void> {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L90: `  const cookieStore = await cookies();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L91: `  const token = cookieStore.get(AUTH_SESSION_COOKIE)?.value;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L92: `  if (token) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L93: `    await prisma.authSession.deleteMany({ where: { token } });`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L94: `    cookieStore.delete(AUTH_SESSION_COOKIE);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L95: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L96: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L97: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L98: `// ─── Edit Token Functions ─────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L99: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L100: `export function generateEditToken(): string {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L101: `  return crypto.randomUUID();`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L102: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L103: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L104: `function editTokenCookieName(gameId: string): string {`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L105: `  return \`edit_token_${gameId}\`;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L106: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L107: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L108: `export async function setEditTokenCookie(`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L109: `  gameId: string,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L110: `  editToken: string`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L111: `): Promise<void> {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L112: `  const cookieStore = await cookies();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L113: `  cookieStore.set(editTokenCookieName(gameId), editToken, {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L114: `    httpOnly: true,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L115: `    secure: process.env.NODE_ENV === "production",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L116: `    sameSite: "lax",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L117: `    maxAge: 60 * 60 * 24 * 365, // 1 year`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L118: `    path: "/",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L119: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L120: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L121: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L122: `export async function canEditGame(gameId: string): Promise<boolean> {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L123: `  const game = await prisma.game.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L124: `    where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L125: `    select: { editToken: true, ownerId: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L126: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L127: `  if (!game) return false;`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L128: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L129: `  // Account-owned games require the owner account to be signed in.`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L130: `  const user = await getCurrentUser();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L131: `  if (game.ownerId) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L132: `    return !!user && game.ownerId === user.id;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L133: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L134: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L135: `  // Anonymous-owned games can be edited by the guest that holds the token.`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L136: `  const cookieStore = await cookies();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L137: `  const cookieToken = cookieStore.get(editTokenCookieName(gameId))?.value;`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L138: `  if (game.editToken && cookieToken === game.editToken) return true;`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L139: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L140: `  return false;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L141: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L142: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L143: `export async function getOwnedGameIds(): Promise<string[]> {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L144: `  const gameIds: string[] = [];`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L145: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L146: `  // 1. Collect edit-token-based games`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L147: `  const cookieStore = await cookies();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L148: `  const allCookies = cookieStore.getAll();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L149: `  for (const cookie of allCookies) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L150: `    if (cookie.name.startsWith("edit_token_")) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L151: `      const gameId = cookie.name.replace("edit_token_", "");`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L152: `      const game = await prisma.game.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L153: `        where: { id: gameId },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L154: `        select: { editToken: true, ownerId: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L155: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L156: `      if (game && !game.ownerId && game.editToken === cookie.value) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L157: `        gameIds.push(gameId);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L158: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L159: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L160: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L161: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L162: `  // 2. Collect account-owned games`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L163: `  const user = await getCurrentUser();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L164: `  if (user) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L165: `    const accountGames = await prisma.game.findMany({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L166: `      where: { ownerId: user.id },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L167: `      select: { id: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L168: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L169: `    for (const g of accountGames) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L170: `      if (!gameIds.includes(g.id)) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L171: `        gameIds.push(g.id);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L172: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L173: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L174: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L175: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L176: `  return gameIds;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L177: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L178: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
