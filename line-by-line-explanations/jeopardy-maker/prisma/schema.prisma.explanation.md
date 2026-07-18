# Line-by-Line Explanation: `jeopardy-maker\prisma\schema.prisma`

Senior-dev teaching notes for every original line in this file.

Total source lines: 223

- L1: `// This is your Prisma schema file,`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L2: `// learn more about it in the docs: https://pris.ly/d/prisma-schema`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L3: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L4: `generator client {`
  Explanation: Declares a Prisma generator; this controls code artifacts produced from schema definitions.
- L5: `  provider = "prisma-client"`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L6: `  output   = "../src/generated/prisma"`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L7: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L8: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L9: `datasource db {`
  Explanation: Declares the database connection source used by Prisma at runtime.
- L10: `  provider = "sqlite"`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L11: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L12: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L13: `// ─── Users ───────────────────────────────────────────────────────`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L14: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L15: `model User {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L16: `  id           String   @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L17: `  email        String   @unique`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L18: `  name         String?`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L19: `  passwordHash String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L20: `  createdAt    DateTime @default(now())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L21: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L22: `  games        Game[]        @relation("UserGames")`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L23: `  authSessions AuthSession[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L24: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L25: `  @@index([createdAt])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L26: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L27: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L28: `model AuthSession {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L29: `  id        String   @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L30: `  userId    String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L31: `  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L32: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L33: `  token     String   @unique`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L34: `  expiresAt DateTime`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L35: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L36: `  createdAt DateTime @default(now())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L37: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L38: `  @@index([userId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L39: `  @@index([token])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L40: `  @@index([expiresAt])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L41: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L42: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L43: `// ─── Games ───────────────────────────────────────────────────────`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L44: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L45: `model Game {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L46: `  id      String @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L47: `  ownerId String?`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L48: `  owner   User?  @relation("UserGames", fields: [ownerId], references: [id])`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L49: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L50: `  title       String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L51: `  description String?`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L52: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L53: `  // SQLite doesn't support enums. Valid values: "PRIVATE", "UNLISTED", "PUBLIC"`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L54: `  visibility String @default("PRIVATE")`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L55: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L56: `  // Valid values: "USER", "OFFICIAL"`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L57: `  sourceType      String  @default("USER")`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L58: `  officialVersion Int?`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L59: `  slug            String? @unique // stable identifier for official game seeding`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L60: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L61: `  sourceGameId String?`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L62: `  sourceGame   Game?  @relation("GameCopy", fields: [sourceGameId], references: [id])`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L63: `  copies       Game[] @relation("GameCopy")`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L64: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L65: `  // Edit token for anonymous ownership`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L66: `  editToken String? @unique`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L67: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L68: `  createdAt DateTime @default(now())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L69: `  updatedAt DateTime @updatedAt`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L70: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L71: `  rounds    Round[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L72: `  finalClue FinalClue?`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L73: `  sessions  Session[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L74: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L75: `  @@index([ownerId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L76: `  @@index([visibility])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L77: `  @@index([sourceType])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L78: `  @@index([createdAt])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L79: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L80: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L81: `// ─── Game Structure ──────────────────────────────────────────────`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L82: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L83: `model Round {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L84: `  id     String @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L85: `  gameId String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L86: `  game   Game   @relation(fields: [gameId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L87: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L88: `  number Int // 1 or 2`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L89: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L90: `  categories Category[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L91: `  createdAt  DateTime   @default(now())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L92: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L93: `  @@unique([gameId, number])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L94: `  @@index([gameId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L95: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L96: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L97: `model Category {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L98: `  id      String @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L99: `  roundId String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L100: `  round   Round  @relation(fields: [roundId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L101: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L102: `  name  String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L103: `  order Int // 0..5`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L104: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L105: `  clues Clue[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L106: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L107: `  @@unique([roundId, order])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L108: `  @@index([roundId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L109: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L110: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L111: `model Clue {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L112: `  id         String   @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L113: `  categoryId String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L114: `  category   Category @relation(fields: [categoryId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L115: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L116: `  order Int // 1..5`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L117: `  value Int`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L118: `  question  String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L119: `  answer    String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L120: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L121: `  dailyDouble Boolean @default(false)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L122: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L123: `  revealedIn RevealedClue[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L124: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L125: `  @@unique([categoryId, order])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L126: `  @@index([categoryId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L127: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L128: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L129: `model FinalClue {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L130: `  id     String @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L131: `  gameId String @unique`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L132: `  game   Game   @relation(fields: [gameId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L133: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L134: `  category String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L135: `  question String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L136: `  answer   String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L137: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L138: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L139: `// ─── Play Sessions ───────────────────────────────────────────────`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L140: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L141: `model Session {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L142: `  id     String @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L143: `  gameId String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L144: `  game   Game   @relation(fields: [gameId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L145: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L146: `  createdAt DateTime @default(now())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L147: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L148: `  state         SessionState?`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L149: `  players       SessionPlayer[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L150: `  revealedClues RevealedClue[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L151: `  actionLog     ActionLog[]`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L152: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L153: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L154: `model SessionPlayer {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L155: `  id        String  @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L156: `  sessionId String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L157: `  session   Session @relation(fields: [sessionId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L158: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L159: `  name  String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L160: `  score Int @default(0)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L161: `  order Int // 0..N-1`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L162: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L163: `  @@unique([sessionId, order])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L164: `  @@index([sessionId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L165: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L166: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L167: `model SessionState {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L168: `  id        String  @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L169: `  sessionId String  @unique`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L170: `  session   Session @relation(fields: [sessionId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L171: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L172: `  roundNumber  Int     @default(1) // 1, 2, or 3 (final)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L173: `  activeClueId String?`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L174: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L175: `  // Valid values: "BOARD", "CLUE_OPEN", "DAILY_DOUBLE", "FINAL_WAGER", "FINAL_ANSWER", "COMPLETE"`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L176: `  status String @default("BOARD")`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L177: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L178: `  // Daily double in-progress state (JSON string)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L179: `  // Structure: { "clueId": string, "playerOrder": number, "wager": number }`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L180: `  dailyDoubleJson String @default("{}")`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L181: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L182: `  // Monotonic version counter for optimistic concurrency control`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L183: `  version Int @default(0)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L184: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L185: `  updatedAt DateTime @updatedAt`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L186: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L187: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L188: `// Normalized table replacing revealedClueIdsJson`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L189: `model RevealedClue {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L190: `  id        String  @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L191: `  sessionId String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L192: `  session   Session @relation(fields: [sessionId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L193: `  clueId    String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L194: `  clue      Clue    @relation(fields: [clueId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L195: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L196: `  @@unique([sessionId, clueId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L197: `  @@index([sessionId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L198: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L199: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L200: `// ─── Action Log (Event Sourcing for Scores) ──────────────────────`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L201: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L202: `model ActionLog {`
  Explanation: Defines a Prisma model, which maps application data to a database table.
- L203: `  id        String  @id @default(cuid())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L204: `  sessionId String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L205: `  session   Session @relation(fields: [sessionId], references: [id], onDelete: Cascade)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L206: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L207: `  // Monotonic sequence number within the session`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L208: `  sequence Int`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L209: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L210: `  // Valid values: "CLUE_CORRECT", "CLUE_INCORRECT", "DAILY_DOUBLE_CORRECT",`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L211: `  //              "DAILY_DOUBLE_INCORRECT", "FINAL_CORRECT", "FINAL_INCORRECT"`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L212: `  type String`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L213: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L214: `  playerOrder Int`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L215: `  delta       Int     // signed score change (+200, -200, +wager, -wager)`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L216: `  clueId      String? // null for final jeopardy`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L217: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L218: `  createdAt DateTime @default(now())`
  Explanation: Defines a schema field or setting; field types and attributes shape generated client behavior.
- L219: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L220: `  @@unique([sessionId, sequence])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L221: `  @@index([sessionId])`
  Explanation: Adds a Prisma attribute controlling indexes, relations, defaults, or constraints.
- L222: `}`
  Explanation: Closes the current schema block; scope boundaries matter for valid Prisma syntax.
- L223: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
