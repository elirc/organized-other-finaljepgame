# Line-by-Line Explanation: `jeopardy-maker\prisma\seed.ts`

Senior-dev teaching notes for every original line in this file.

Total source lines: 333

- L1: `import { PrismaClient } from "../src/generated/prisma/client";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L2: `import { PrismaBetterSqlite3 } from "@prisma/adapter-better-sqlite3";`
  Explanation: Imports a dependency so this module can use external code; keep imports explicit to make coupling obvious.
- L3: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L4: `const adapter = new PrismaBetterSqlite3({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L5: `  url: process.env.DATABASE_URL || "file:./prisma/dev.db",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L6: `});`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L7: `const prisma = new PrismaClient({ adapter });`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L8: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L9: `interface SeedGame {`
  Explanation: Defines a TypeScript type contract; strong typing catches misuse before runtime.
- L10: `  slug: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L11: `  title: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L12: `  description: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L13: `  officialVersion: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L14: `  rounds: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L15: `    number: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L16: `    categories: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L17: `      name: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L18: `      order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L19: `      clues: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L20: `        order: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L21: `        value: number;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L22: `        question: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L23: `        answer: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L24: `        dailyDouble: boolean;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L25: `      }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L26: `    }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L27: `  }[];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L28: `  finalClue?: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L29: `    category: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L30: `    question: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L31: `    answer: string;`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L32: `  };`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L33: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L34: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L35: `const officialGames: SeedGame[] = [`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L36: `  {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L37: `    slug: "general-knowledge-101",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L38: `    title: "General Knowledge 101",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L39: `    description:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L40: `      "A fun introductory game covering science, history, geography, pop culture, and more!",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L41: `    officialVersion: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L42: `    rounds: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L43: `      {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L44: `        number: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L45: `        categories: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L46: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L47: `            name: "Science",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L48: `            order: 0,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L49: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L50: `              { order: 1, value: 200, question: "This planet is known as the Red Planet.", answer: "What is Mars?", dailyDouble: false },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L51: `              { order: 2, value: 400, question: "This element has the chemical symbol 'O'.", answer: "What is Oxygen?", dailyDouble: fals...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L52: `              { order: 3, value: 600, question: "This force keeps us on the ground.", answer: "What is gravity?", dailyDouble: false },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L53: `              { order: 4, value: 800, question: "This organ pumps blood through the human body.", answer: "What is the heart?", dailyDoub...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L54: `              { order: 5, value: 1000, question: "This scientist developed the theory of general relativity.", answer: "Who is Albert Ein...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L55: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L56: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L57: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L58: `            name: "U.S. History",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L59: `            order: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L60: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L61: `              { order: 1, value: 200, question: "This document declared independence from Britain in 1776.", answer: "What is the Declara...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L62: `              { order: 2, value: 400, question: "This president issued the Emancipation Proclamation.", answer: "Who is Abraham Lincoln?"...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L63: `              { order: 3, value: 600, question: "This war was fought between the North and South from 1861-1865.", answer: "What is the C...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L64: `              { order: 4, value: 800, question: "This amendment gave women the right to vote.", answer: "What is the 19th Amendment?", da...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L65: `              { order: 5, value: 1000, question: "This event on December 7, 1941 brought the U.S. into WWII.", answer: "What is the attac...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L66: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L67: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L68: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L69: `            name: "Geography",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L70: `            order: 2,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L71: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L72: `              { order: 1, value: 200, question: "This is the largest ocean on Earth.", answer: "What is the Pacific Ocean?", dailyDouble:...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L73: `              { order: 2, value: 400, question: "This country has the largest population in the world.", answer: "What is India?", dailyD...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L74: `              { order: 3, value: 600, question: "This is the longest river in Africa.", answer: "What is the Nile?", dailyDouble: false },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L75: `              { order: 4, value: 800, question: "This mountain is the tallest in the world.", answer: "What is Mount Everest?", dailyDoub...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L76: `              { order: 5, value: 1000, question: "This desert is the largest hot desert in the world.", answer: "What is the Sahara?", da...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L77: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L78: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L79: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L80: `            name: "Pop Culture",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L81: `            order: 3,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L82: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L83: `              { order: 1, value: 200, question: "This wizard attends Hogwarts School of Witchcraft and Wizardry.", answer: "Who is Harry ...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L84: `              { order: 2, value: 400, question: "This superhero is also known as the Man of Steel.", answer: "Who is Superman?", dailyDou...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L85: `              { order: 3, value: 600, question: "This animated film features a clownfish named Marlin searching for his son.", answer: "W...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L86: `              { order: 4, value: 800, question: "This band sang 'Bohemian Rhapsody'.", answer: "Who is Queen?", dailyDouble: false },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L87: `              { order: 5, value: 1000, question: "This TV show features dragons and the Iron Throne.", answer: "What is Game of Thrones?"...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L88: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L89: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L90: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L91: `            name: "Food & Drink",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L92: `            order: 4,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L93: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L94: `              { order: 1, value: 200, question: "This Italian dish is made with flat pasta sheets, meat sauce, and cheese.", answer: "Wha...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L95: `              { order: 2, value: 400, question: "This fruit is the main ingredient in guacamole.", answer: "What is an avocado?", dailyDo...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L96: `              { order: 3, value: 600, question: "This country is famous for sushi and ramen.", answer: "What is Japan?", dailyDouble: fal...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L97: `              { order: 4, value: 800, question: "This spice gives curry its yellow color.", answer: "What is turmeric?", dailyDouble: fal...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L98: `              { order: 5, value: 1000, question: "This French pastry is made of choux dough and filled with cream.", answer: "What is an ...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L99: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L100: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L101: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L102: `            name: "Sports",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L103: `            order: 5,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L104: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L105: `              { order: 1, value: 200, question: "This sport uses a round orange ball and a hoop.", answer: "What is basketball?", dailyDo...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L106: `              { order: 2, value: 400, question: "This country has won the most FIFA World Cup titles.", answer: "What is Brazil?", dailyD...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L107: `              { order: 3, value: 600, question: "This tennis Grand Slam is played on grass courts.", answer: "What is Wimbledon?", dailyD...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L108: `              { order: 4, value: 800, question: "This boxer was known as 'The Greatest' and could 'float like a butterfly'.", answer: "Wh...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L109: `              { order: 5, value: 1000, question: "This event is held every four years and features athletes from around the world.", answ...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L110: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L111: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L112: `        ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L113: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L114: `    ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L115: `    finalClue: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L116: `      category: "World Leaders",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L117: `      question:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L118: `        "This leader, who served as President of South Africa from 1994-1999, spent 27 years in prison before becoming the nation's first...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L119: `      answer: "Who is Nelson Mandela?",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L120: `    },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L121: `  },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L122: `  {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L123: `    slug: "passover-seder-challenge",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L124: `    title: "Passover Seder Challenge",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L125: `    description:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L126: `      "A prebuilt Jewish/Passover game covering Seder symbols, the Exodus story, the Four Questions, and the Ten Plagues.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L127: `    officialVersion: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L128: `    rounds: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L129: `      {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L130: `        number: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L131: `        categories: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L132: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L133: `            name: "Seder Plate Symbols",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L134: `            order: 0,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L135: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L136: `              { order: 1, value: 200, question: "This bitter herb, often horseradish, represents the bitterness of slavery in Egypt.", an...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L137: `              { order: 2, value: 400, question: "This sweet fruit-and-nut mixture symbolizes the mortar used by Hebrew slaves.", answer: ...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L138: `              { order: 3, value: 600, question: "This roasted item on the Seder plate symbolizes the Passover sacrifice in Temple times."...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L139: `              { order: 4, value: 800, question: "This vegetable is dipped in salt water early in the Seder.", answer: "What is karpas?", ...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L140: `              { order: 5, value: 1000, question: "This egg on the Seder plate symbolizes the festival offering and mourning for the destr...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L141: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L142: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L143: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L144: `            name: "Seder Order",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L145: `            order: 1,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L146: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L147: `              { order: 1, value: 200, question: "The Hebrew word for the ritual Passover meal literally means this.", answer: "What is or...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L148: `              { order: 2, value: 400, question: "Kadesh is this numbered step in the traditional 15-step Seder order.", answer: "What is ...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L149: `              { order: 3, value: 600, question: "This section of the Seder is when the Exodus story is told.", answer: "What is Maggid?",...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L150: `              { order: 4, value: 800, question: "The hidden afikoman is eaten during this Seder step.", answer: "What is Tzafun?", dailyD...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L151: `              { order: 5, value: 1000, question: "This late Seder section includes songs of praise such as Hallel.", answer: "What is Hal...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L152: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L153: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L154: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L155: `            name: "Four Questions & Cups",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L156: `            order: 2,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L157: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L158: `              { order: 1, value: 200, question: "Traditionally, this person asks or sings the Four Questions (Ma Nishtanah).", answer: "W...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L159: `              { order: 2, value: 400, question: "This many cups of wine or grape juice are drunk during the Seder.", answer: "What is fou...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L160: `              { order: 3, value: 600, question: "One Four Question asks why, on this night, we dip foods this many times.", answer: "What...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L161: `              { order: 4, value: 800, question: "Another Four Question asks why, on this night, we eat only this bread and not chametz.",...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L162: `              { order: 5, value: 1000, question: "When drinking the four cups, many participants recline to this side as a symbol of free...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L163: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L164: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L165: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L166: `            name: "Ten Plagues",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L167: `            order: 3,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L168: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L169: `              { order: 1, value: 200, question: "The first plague turned the Nile River into this.", answer: "What is blood?", dailyDoubl...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L170: `              { order: 2, value: 400, question: "This plague came right after blood in the traditional order.", answer: "What are frogs?"...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L171: `              { order: 3, value: 600, question: "This tiny pest is usually listed as the third plague.", answer: "What are lice?", dailyD...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L172: `              { order: 4, value: 800, question: "The ninth plague, choshech, is translated as this.", answer: "What is darkness?", dailyD...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L173: `              { order: 5, value: 1000, question: "The tenth and final plague was the death of these in Egypt.", answer: "Who are the firs...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L174: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L175: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L176: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L177: `            name: "Exodus Story",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L178: `            order: 4,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L179: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L180: `              { order: 1, value: 200, question: "This prophet confronted Pharaoh and led the Israelites out of Egypt.", answer: "Who is M...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L181: `              { order: 2, value: 400, question: "Fill in the famous demand to Pharaoh: Let my people ____.", answer: "What is go?", daily...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L182: `              { order: 3, value: 600, question: "After leaving Egypt, the Israelites crossed this sea.", answer: "What is the Red Sea (Se...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L183: `              { order: 4, value: 800, question: "Passover begins on the 15th of this Hebrew month.", answer: "What is Nisan?", dailyDoubl...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L184: `              { order: 5, value: 1000, question: "The Torah command linked to Passover says to eat matzah for this many days in Israel.",...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L185: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L186: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L187: `          {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L188: `            name: "Passover Traditions",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L189: `            order: 5,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L190: `            clues: [`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L191: `              { order: 1, value: 200, question: "Leavened food removed from Jewish homes before Passover is called this.", answer: "What ...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L192: `              { order: 2, value: 400, question: "A special cup is poured for this prophet during the Seder.", answer: "Who is Elijah?", d...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L193: `              { order: 3, value: 600, question: "Children often search for this hidden matzah piece at the Seder.", answer: "What is the ...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L194: `              { order: 4, value: 800, question: "Outside Israel (in the diaspora), Passover is observed for this many days.", answer: "Wh...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L195: `              { order: 5, value: 1000, question: "The Seder often ends with this phrase: Next year in ____.", answer: "What is Jerusalem?...`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L196: `            ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L197: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L198: `        ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L199: `      },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L200: `    ],`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L201: `    finalClue: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L202: `      category: "Seder Songs",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L203: `      question:`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L204: `        "This Seder song's title means 'it would have been enough' and thanks God for many acts of redemption.",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L205: `      answer: "What is Dayenu?",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L206: `    },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L207: `  },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L208: `];`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L209: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L210: `async function seed() {`
  Explanation: Declares a function; keep functions focused on one responsibility for easier testing.
- L211: `  console.log("Seeding official games...");`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L212: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L213: `  for (const gameData of officialGames) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L214: `    console.log(\`  Seeding: ${gameData.title} (slug: ${gameData.slug})\`);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L215: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L216: `    await prisma.$transaction(async (tx) => {`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L217: `      // Upsert the game by slug`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L218: `      const existing = await tx.game.findUnique({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L219: `        where: { slug: gameData.slug },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L220: `        select: { id: true },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L221: `      });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L222: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L223: `      if (existing) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L224: `        // Delete existing rounds (cascade cleans up categories, clues)`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L225: `        await tx.round.deleteMany({ where: { gameId: existing.id } });`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L226: `        await tx.finalClue.deleteMany({ where: { gameId: existing.id } });`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L227: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L228: `        // Update game metadata`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L229: `        await tx.game.update({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L230: `          where: { id: existing.id },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L231: `          data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L232: `            title: gameData.title,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L233: `            description: gameData.description,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L234: `            officialVersion: gameData.officialVersion,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L235: `            visibility: "PUBLIC",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L236: `            sourceType: "OFFICIAL",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L237: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L238: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L239: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L240: `        // Re-create rounds`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L241: `        for (const round of gameData.rounds) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L242: `          const newRound = await tx.round.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L243: `            data: { gameId: existing.id, number: round.number },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L244: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L245: `          for (const cat of round.categories) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L246: `            const newCat = await tx.category.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L247: `              data: { roundId: newRound.id, name: cat.name, order: cat.order },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L248: `            });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L249: `            await tx.clue.createMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L250: `              data: cat.clues.map((c) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L251: `                categoryId: newCat.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L252: `                order: c.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L253: `                value: c.value,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L254: `                question: c.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L255: `                answer: c.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L256: `                dailyDouble: c.dailyDouble,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L257: `              })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L258: `            });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L259: `          }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L260: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L261: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L262: `        if (gameData.finalClue) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L263: `          await tx.finalClue.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L264: `            data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L265: `              gameId: existing.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L266: `              category: gameData.finalClue.category,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L267: `              question: gameData.finalClue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L268: `              answer: gameData.finalClue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L269: `            },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L270: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L271: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L272: `      } else {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L273: `        // Create new game`
  Explanation: Inline comment describing intent; prefer comments for why, not what the code already states.
- L274: `        const game = await tx.game.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L275: `          data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L276: `            title: gameData.title,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L277: `            description: gameData.description,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L278: `            slug: gameData.slug,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L279: `            visibility: "PUBLIC",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L280: `            sourceType: "OFFICIAL",`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L281: `            officialVersion: gameData.officialVersion,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L282: `          },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L283: `        });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L284: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L285: `        for (const round of gameData.rounds) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L286: `          const newRound = await tx.round.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L287: `            data: { gameId: game.id, number: round.number },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L288: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L289: `          for (const cat of round.categories) {`
  Explanation: Begins an iteration block; confirm loop bounds to avoid off-by-one errors.
- L290: `            const newCat = await tx.category.create({`
  Explanation: Declares a block-scoped constant; prefer `const` by default to prevent accidental reassignment.
- L291: `              data: { roundId: newRound.id, name: cat.name, order: cat.order },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L292: `            });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L293: `            await tx.clue.createMany({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L294: `              data: cat.clues.map((c) => ({`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L295: `                categoryId: newCat.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L296: `                order: c.order,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L297: `                value: c.value,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L298: `                question: c.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L299: `                answer: c.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L300: `                dailyDouble: c.dailyDouble,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L301: `              })),`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L302: `            });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L303: `          }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L304: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L305: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L306: `        if (gameData.finalClue) {`
  Explanation: Starts a conditional branch; conditions should be readable and side-effect free when possible.
- L307: `          await tx.finalClue.create({`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L308: `            data: {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L309: `              gameId: game.id,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L310: `              category: gameData.finalClue.category,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L311: `              question: gameData.finalClue.question,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L312: `              answer: gameData.finalClue.answer,`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L313: `            },`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L314: `          });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L315: `        }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L316: `      }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L317: `    });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L318: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L319: `    console.log(\`  Done: ${gameData.title}\`);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L320: `  }`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L321: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L322: `  console.log("Seeding complete!");`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L323: `}`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L324: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
- L325: `seed()`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L326: `  .catch((e) => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L327: `    console.error("Seed error:", e);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L328: `    process.exit(1);`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L329: `  })`
  Explanation: Continues the current statement or expression; read surrounding lines to understand the full operation.
- L330: `  .finally(async () => {`
  Explanation: Opens a new code block; matching indentation with scope prevents logic mistakes.
- L331: `    await prisma.$disconnect();`
  Explanation: Waits for an async operation; this keeps dependent logic in execution order.
- L332: `  });`
  Explanation: Closes the current block/expression; verify this brace aligns with the intended opening scope.
- L333: `[blank]`
  Explanation: Intentional blank line used to separate logical chunks and reduce cognitive load while reading.
