# Line-by-Line Explanation: `jeopardy-maker\src\app\layout.tsx`

Senior-dev teaching notes for every original line in this file.

Total source lines: 67

- L1: `import type { Metadata } from "next";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L2: `import { Geist, Geist_Mono } from "next/font/google";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L3: `import Link from "next/link";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L4: `import { getCurrentUser } from "@/lib/auth";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L5: `import AuthNav from "@/components/AuthNav";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L6: `import "./globals.css";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L7: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L8: `const geistSans = Geist({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L9: `  variable: "--font-geist-sans",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L10: `  subsets: ["latin"],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L11: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L12: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L13: `const geistMono = Geist_Mono({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L14: `  variable: "--font-geist-mono",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L15: `  subsets: ["latin"],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L16: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L17: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L18: `export const metadata: Metadata = {`
  Explanation: Exports a symbol from this module so other files can reuse it; exporting intentionally keeps boundaries clean.
- L19: `  title: "Jeopardy Maker",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L20: `  description: "Create and play custom Jeopardy games",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L21: `};`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L22: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L23: `export default async function RootLayout({`
  Explanation: Exports the module's primary API; consumers can import it without named braces.
- L24: `  children,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L25: `}: Readonly<{`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L26: `  children: React.ReactNode;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: `}>) {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L28: `  const user = await getCurrentUser();`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L29: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L30: `  return (`
  Explanation: Returns a value from the current function; explicit returns make control flow easier to reason about.
- L31: `    <html lang="en">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L32: `      <body className={\`${geistSans.variable} ${geistMono.variable}\`}>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L33: `        <nav className="bg-[var(--header-bg)] border-b border-gray-700">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L34: `          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L35: `            <div className="flex items-center justify-between h-14">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L36: `              <Link`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L37: `                href="/"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L38: `                className="text-[var(--jeopardy-gold)] font-bold text-xl tracking-wide"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L39: `              >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L40: `                Jeopardy Maker`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L41: `              </Link>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L42: `              <div className="flex items-center gap-6">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L43: `                <Link`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L44: `                  href="/games"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L45: `                  className="text-gray-300 hover:text-white text-sm font-medium transition-colors"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L46: `                >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L47: `                  Games`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L48: `                </Link>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L49: `                <Link`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L50: `                  href="/games/new"`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L51: `                  className="bg-[var(--jeopardy-gold)] text-[var(--header-bg)] px-4 py-1.5 rounded text-sm font-semibold hover:bg-[var(--...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L52: `                >`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L53: `                  Create`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L54: `                </Link>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L55: `                <AuthNav user={user} />`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L56: `              </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L57: `            </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L58: `          </div>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L59: `        </nav>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L60: `        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L61: `          {children}`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L62: `        </main>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L63: `      </body>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L64: `    </html>`
  Explanation: Renders JSX markup; props and structure here define the component's UI output.
- L65: `  );`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L66: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L67: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
