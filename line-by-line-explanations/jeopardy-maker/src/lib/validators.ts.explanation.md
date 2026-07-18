# Line-by-Line Explanation: `jeopardy-maker\src\lib\validators.ts`

Senior-dev teaching notes for every original line in this file.

Total source lines: 125

- L1: `import { z } from "zod";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L2: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L3: `// ─── Auth ──────────────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L4: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L5: `export const LoginSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L6: `  email: z.string().trim().email("Invalid email address.").max(255),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L7: `  password: z.string().min(1, "Password is required."),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L8: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L9: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L10: `export const RegisterSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L11: `  email: z.string().trim().email("Invalid email address.").max(255),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L12: `  name: z.string().trim().min(1, "Name is required.").max(50).optional(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L13: `  password: z.string().min(8, "Password must be at least 8 characters.").max(128),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L14: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L15: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L16: `// ─── Enum replacements ──────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L17: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L18: `export const VisibilitySchema = z.enum(["PRIVATE", "UNLISTED", "PUBLIC"]);`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L19: `export type Visibility = z.infer<typeof VisibilitySchema>;`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L20: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L21: `export const GameSourceTypeSchema = z.enum(["USER", "OFFICIAL"]);`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L22: `export type GameSourceType = z.infer<typeof GameSourceTypeSchema>;`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L23: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L24: `export const SessionStatusSchema = z.enum([`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L25: `  "BOARD",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: `  "CLUE_OPEN",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: `  "DAILY_DOUBLE",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L28: `  "FINAL_WAGER",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L29: `  "FINAL_ANSWER",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L30: `  "COMPLETE",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L31: `]);`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L32: `export type SessionStatus = z.infer<typeof SessionStatusSchema>;`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L33: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L34: `export const ActionTypeSchema = z.enum([`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L35: `  "CLUE_CORRECT",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L36: `  "CLUE_INCORRECT",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L37: `  "DAILY_DOUBLE_CORRECT",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L38: `  "DAILY_DOUBLE_INCORRECT",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L39: `  "FINAL_CORRECT",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L40: `  "FINAL_INCORRECT",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L41: `]);`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L42: `export type ActionType = z.infer<typeof ActionTypeSchema>;`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L43: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L44: `// ─── Game structure ─────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L45: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L46: `export const GameMetaSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L47: `  title: z.string().trim().min(1).max(100),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L48: `  description: z.string().trim().max(500).optional(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L49: `  visibility: VisibilitySchema.default("PRIVATE"),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L50: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L51: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L52: `export const CategoryNameSchema = z.string().trim().min(1).max(40);`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L53: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L54: `export const ClueSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L55: `  question: z.string().trim().min(1).max(300),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L56: `  answer: z.string().trim().min(1).max(300),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L57: `  value: z.number().int().positive(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L58: `  dailyDouble: z.boolean().default(false),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L59: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L60: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L61: `export const FinalClueSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L62: `  category: z.string().trim().min(1).max(40),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L63: `  question: z.string().trim().min(1).max(300),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L64: `  answer: z.string().trim().min(1).max(300),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L65: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L66: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L67: `// ─── Play session ───────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L68: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L69: `export const PlayerSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L70: `  name: z.string().trim().min(1).max(30),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L71: `  order: z.number().int().min(0),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L72: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L73: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L74: `export const PlayersSchema = z.array(PlayerSchema).min(2).max(6);`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L75: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L76: `// ─── Wager validation ───────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L77: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L78: `export const DailyDoubleWagerSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L79: `  playerOrder: z.number().int().min(0),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L80: `  wager: z.number().int().min(5), // min $5 per Jeopardy rules`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L81: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L82: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L83: `export const FinalWagerSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L84: `  playerOrder: z.number().int().min(0),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L85: `  wager: z.number().int().min(0),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L86: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L87: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L88: `// ─── Import/Export ──────────────────────────────────────────────`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L89: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L90: `export const GameExportSchema = z.object({`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L91: `  version: z.literal(1),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L92: `  title: z.string(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L93: `  description: z.string().optional(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L94: `  rounds: z`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L95: `    .array(`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L96: `      z.object({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L97: `        number: z.number().int().min(1).max(2),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L98: `        categories: z`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L99: `          .array(`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L100: `            z.object({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L101: `              name: z.string(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L102: `              order: z.number().int(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L103: `              clues: z`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L104: `                .array(`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L105: `                  z.object({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L106: `                    order: z.number().int(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L107: `                    value: z.number().int().positive(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L108: `                    question: z.string(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L109: `                    answer: z.string(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L110: `                    dailyDouble: z.boolean(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L111: `                  })`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L112: `                )`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L113: `                .length(5),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L114: `            })`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L115: `          )`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L116: `          .length(6),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L117: `      })`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L118: `    )`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L119: `    .min(1)`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L120: `    .max(2),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L121: `  finalClue: FinalClueSchema.optional(),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L122: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L123: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L124: `export type GameExport = z.infer<typeof GameExportSchema>;`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L125: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
