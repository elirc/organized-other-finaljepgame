# Line-by-Line Explanation: `jeopardy-maker\prisma\migrations\20260208153948_add_auth\migration.sql`

Senior-dev teaching notes for every original line in this file.

Total source lines: 47

- L1: `/*`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L2: `  Warnings:`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L3: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L4: `  - Added the required column \`passwordHash\` to the \`User\` table without a default value. This is not possible if the table is not em...`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L5: `  - Made the column \`email\` on table \`User\` required. This step will fail if there are existing NULL values in that column.`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L6: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L7: `*/`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L8: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L9: `CREATE TABLE "AuthSession" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L10: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L11: `    "userId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L12: `    "token" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L13: `    "expiresAt" DATETIME NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L14: `    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L15: `    CONSTRAINT "AuthSession_userId_fkey" FOREIGN KEY ("userId") REFERENCES "User" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L16: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L17: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L18: `-- RedefineTables`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L19: `PRAGMA defer_foreign_keys=ON;`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L20: `PRAGMA foreign_keys=OFF;`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L21: `CREATE TABLE "new_User" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L22: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L23: `    "email" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L24: `    "name" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L25: `    "passwordHash" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L26: `    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L27: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L28: `INSERT INTO "new_User" ("createdAt", "email", "id", "name") SELECT "createdAt", "email", "id", "name" FROM "User";`
  Explanation: Inserts rows into a table; seed data should be deterministic for reproducible setups.
- L29: `DROP TABLE "User";`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L30: `ALTER TABLE "new_User" RENAME TO "User";`
  Explanation: Modifies an existing table; migrations should be backward-safe for deployed environments.
- L31: `CREATE UNIQUE INDEX "User_email_key" ON "User"("email");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L32: `CREATE INDEX "User_createdAt_idx" ON "User"("createdAt");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L33: `PRAGMA foreign_keys=ON;`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L34: `PRAGMA defer_foreign_keys=OFF;`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L35: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L36: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L37: `CREATE UNIQUE INDEX "AuthSession_token_key" ON "AuthSession"("token");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L38: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L39: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L40: `CREATE INDEX "AuthSession_userId_idx" ON "AuthSession"("userId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L41: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L42: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L43: `CREATE INDEX "AuthSession_token_idx" ON "AuthSession"("token");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L44: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L45: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L46: `CREATE INDEX "AuthSession_expiresAt_idx" ON "AuthSession"("expiresAt");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L47: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
