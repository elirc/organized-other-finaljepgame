# Line-by-Line Explanation: `jeopardy-maker\prisma\migrations\20260208034320_init\migration.sql`

Senior-dev teaching notes for every original line in this file.

Total source lines: 185

- L1: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L2: `CREATE TABLE "User" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L3: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L4: `    "email" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L5: `    "name" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L6: `    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L7: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L8: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L9: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L10: `CREATE TABLE "Game" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L11: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L12: `    "ownerId" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L13: `    "title" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L14: `    "description" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L15: `    "visibility" TEXT NOT NULL DEFAULT 'PRIVATE',`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L16: `    "sourceType" TEXT NOT NULL DEFAULT 'USER',`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L17: `    "officialVersion" INTEGER,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L18: `    "slug" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L19: `    "sourceGameId" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L20: `    "editToken" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L21: `    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L22: `    "updatedAt" DATETIME NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L23: `    CONSTRAINT "Game_ownerId_fkey" FOREIGN KEY ("ownerId") REFERENCES "User" ("id") ON DELETE SET NULL ON UPDATE CASCADE,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L24: `    CONSTRAINT "Game_sourceGameId_fkey" FOREIGN KEY ("sourceGameId") REFERENCES "Game" ("id") ON DELETE SET NULL ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L25: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L26: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L27: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L28: `CREATE TABLE "Round" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L29: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L30: `    "gameId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L31: `    "number" INTEGER NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L32: `    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L33: `    CONSTRAINT "Round_gameId_fkey" FOREIGN KEY ("gameId") REFERENCES "Game" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L34: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L35: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L36: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L37: `CREATE TABLE "Category" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L38: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L39: `    "roundId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L40: `    "name" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L41: `    "order" INTEGER NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L42: `    CONSTRAINT "Category_roundId_fkey" FOREIGN KEY ("roundId") REFERENCES "Round" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L43: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L44: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L45: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L46: `CREATE TABLE "Clue" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L47: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L48: `    "categoryId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L49: `    "order" INTEGER NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L50: `    "value" INTEGER NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L51: `    "question" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L52: `    "answer" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L53: `    "dailyDouble" BOOLEAN NOT NULL DEFAULT false,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L54: `    CONSTRAINT "Clue_categoryId_fkey" FOREIGN KEY ("categoryId") REFERENCES "Category" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L55: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L56: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L57: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L58: `CREATE TABLE "FinalClue" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L59: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L60: `    "gameId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L61: `    "category" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L62: `    "question" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L63: `    "answer" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L64: `    CONSTRAINT "FinalClue_gameId_fkey" FOREIGN KEY ("gameId") REFERENCES "Game" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L65: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L66: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L67: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L68: `CREATE TABLE "Session" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L69: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L70: `    "gameId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L71: `    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L72: `    CONSTRAINT "Session_gameId_fkey" FOREIGN KEY ("gameId") REFERENCES "Game" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L73: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L74: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L75: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L76: `CREATE TABLE "SessionPlayer" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L77: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L78: `    "sessionId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L79: `    "name" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L80: `    "score" INTEGER NOT NULL DEFAULT 0,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L81: `    "order" INTEGER NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L82: `    CONSTRAINT "SessionPlayer_sessionId_fkey" FOREIGN KEY ("sessionId") REFERENCES "Session" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L83: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L84: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L85: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L86: `CREATE TABLE "SessionState" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L87: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L88: `    "sessionId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L89: `    "roundNumber" INTEGER NOT NULL DEFAULT 1,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L90: `    "activeClueId" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L91: `    "status" TEXT NOT NULL DEFAULT 'BOARD',`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L92: `    "dailyDoubleJson" TEXT NOT NULL DEFAULT '{}',`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L93: `    "version" INTEGER NOT NULL DEFAULT 0,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L94: `    "updatedAt" DATETIME NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L95: `    CONSTRAINT "SessionState_sessionId_fkey" FOREIGN KEY ("sessionId") REFERENCES "Session" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L96: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L97: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L98: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L99: `CREATE TABLE "RevealedClue" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L100: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L101: `    "sessionId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L102: `    "clueId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L103: `    CONSTRAINT "RevealedClue_sessionId_fkey" FOREIGN KEY ("sessionId") REFERENCES "Session" ("id") ON DELETE CASCADE ON UPDATE CASCADE,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L104: `    CONSTRAINT "RevealedClue_clueId_fkey" FOREIGN KEY ("clueId") REFERENCES "Clue" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L105: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L106: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L107: `-- CreateTable`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L108: `CREATE TABLE "ActionLog" (`
  Explanation: Creates a new table definition; schema choices here directly affect query performance and integrity.
- L109: `    "id" TEXT NOT NULL PRIMARY KEY,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L110: `    "sessionId" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L111: `    "sequence" INTEGER NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L112: `    "type" TEXT NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L113: `    "playerOrder" INTEGER NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L114: `    "delta" INTEGER NOT NULL,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L115: `    "clueId" TEXT,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L116: `    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L117: `    CONSTRAINT "ActionLog_sessionId_fkey" FOREIGN KEY ("sessionId") REFERENCES "Session" ("id") ON DELETE CASCADE ON UPDATE CASCADE`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L118: `);`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L119: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L120: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L121: `CREATE UNIQUE INDEX "User_email_key" ON "User"("email");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L122: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L123: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L124: `CREATE INDEX "User_createdAt_idx" ON "User"("createdAt");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L125: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L126: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L127: `CREATE UNIQUE INDEX "Game_slug_key" ON "Game"("slug");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L128: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L129: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L130: `CREATE UNIQUE INDEX "Game_editToken_key" ON "Game"("editToken");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L131: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L132: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L133: `CREATE INDEX "Game_ownerId_idx" ON "Game"("ownerId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L134: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L135: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L136: `CREATE INDEX "Game_visibility_idx" ON "Game"("visibility");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L137: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L138: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L139: `CREATE INDEX "Game_sourceType_idx" ON "Game"("sourceType");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L140: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L141: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L142: `CREATE INDEX "Game_createdAt_idx" ON "Game"("createdAt");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L143: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L144: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L145: `CREATE INDEX "Round_gameId_idx" ON "Round"("gameId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L146: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L147: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L148: `CREATE UNIQUE INDEX "Round_gameId_number_key" ON "Round"("gameId", "number");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L149: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L150: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L151: `CREATE INDEX "Category_roundId_idx" ON "Category"("roundId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L152: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L153: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L154: `CREATE UNIQUE INDEX "Category_roundId_order_key" ON "Category"("roundId", "order");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L155: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L156: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L157: `CREATE INDEX "Clue_categoryId_idx" ON "Clue"("categoryId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L158: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L159: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L160: `CREATE UNIQUE INDEX "Clue_categoryId_order_key" ON "Clue"("categoryId", "order");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L161: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L162: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L163: `CREATE UNIQUE INDEX "FinalClue_gameId_key" ON "FinalClue"("gameId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L164: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L165: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L166: `CREATE INDEX "SessionPlayer_sessionId_idx" ON "SessionPlayer"("sessionId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L167: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L168: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L169: `CREATE UNIQUE INDEX "SessionPlayer_sessionId_order_key" ON "SessionPlayer"("sessionId", "order");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L170: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L171: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L172: `CREATE UNIQUE INDEX "SessionState_sessionId_key" ON "SessionState"("sessionId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L173: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L174: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L175: `CREATE INDEX "RevealedClue_sessionId_idx" ON "RevealedClue"("sessionId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L176: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L177: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L178: `CREATE UNIQUE INDEX "RevealedClue_sessionId_clueId_key" ON "RevealedClue"("sessionId", "clueId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L179: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L180: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L181: `CREATE INDEX "ActionLog_sessionId_idx" ON "ActionLog"("sessionId");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L182: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L183: `-- CreateIndex`
  Explanation: Continues the SQL statement; each clause refines data shape, scope, or constraints.
- L184: `CREATE UNIQUE INDEX "ActionLog_sessionId_sequence_key" ON "ActionLog"("sessionId", "sequence");`
  Explanation: Terminates the SQL statement so the database engine knows where execution ends.
- L185: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
