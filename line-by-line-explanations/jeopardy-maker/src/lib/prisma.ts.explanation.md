# Line-by-Line Explanation: `jeopardy-maker\src\lib\prisma.ts`

Senior-dev teaching notes for every original line in this file.

Total source lines: 54

- L1: `import { PrismaClient } from "@/generated/prisma/client";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L2: `import { PrismaBetterSqlite3 } from "@prisma/adapter-better-sqlite3";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L3: `import { existsSync } from "node:fs";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `import path from "node:path";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L5: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L6: `const globalForPrisma = globalThis as unknown as {`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L7: `  prisma: PrismaClient | undefined;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L8: `};`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L9: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L10: `function findProjectRoot(startDir: string): string {`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L11: `  let dir = startDir;`
  Explanation: Declares a mutable variable; use `let` only when reassignment is genuinely required.
- L12: `  while (true) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L13: `    if (existsSync(path.join(dir, "package.json"))) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L14: `      return dir;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L15: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L16: `    const parent = path.dirname(dir);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L17: `    if (parent === dir) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L18: `      return startDir;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L19: `    }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L20: `    dir = parent;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L21: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L22: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L23: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L24: `function resolveDatabaseUrl(rawUrl: string | undefined): string {`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L25: `  const url = rawUrl || "file:./dev.db";`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L26: `  if (!url.startsWith("file:")) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L27: `    return url;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L28: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L29: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L30: `  const sqlitePath = url.slice("file:".length);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L31: `  if (sqlitePath === ":memory:") {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L32: `    return url;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L33: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L34: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L35: `  const normalizedPath = sqlitePath.replace(/\//g, path.sep);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L36: `  if (path.isAbsolute(normalizedPath)) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L37: `    return \`file:${normalizedPath.replace(/\\/g, "/")}\`;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L38: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L39: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L40: `  const rootDir = findProjectRoot(process.cwd());`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L41: `  const absolutePath = path.resolve(rootDir, normalizedPath);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L42: `  return \`file:${absolutePath.replace(/\\/g, "/")}\`;`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L43: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L44: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L45: `const databaseUrl = resolveDatabaseUrl(process.env.DATABASE_URL);`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L46: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L47: `const adapter = new PrismaBetterSqlite3({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L48: `  url: databaseUrl,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L49: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L50: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L51: `export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L52: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L53: `if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L54: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
