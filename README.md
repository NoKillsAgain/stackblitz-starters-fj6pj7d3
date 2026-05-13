This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.
import "./globals.css";
import type { ReactNode } from "react";
import ClientShell from "./client-shell";

export const metadata = {
  title: "DeskSplit",
  description: "Multi-agent hedge fund simulator",
};

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body className="bg-[#050507] text-[#E6E6E6]">
        <ClientShell>{children}</ClientShell>
      </body>
    </html>
  );
}
"use client";

import { useState, ReactNode } from "react";
import Sidebar from "./components/Sidebar";
import Header from "./components/Header";

export default function ClientShell({ children }: { children: ReactNode }) {
  const [open, setOpen] = useState(true);

  return (
    <div className="h-screen w-screen overflow-hidden flex bg-[#050507]">
      <Sidebar open={open} />

      <div className="flex flex-col flex-1">
        <Header open={open} setOpen={setOpen} />

        <main className="flex-1 overflow-auto p-8">
          {children}
        </main>
      </div>
    </div>
  );
}
"use client";

import { Menu } from "lucide-react";

type HeaderProps = {
  open: boolean;
  setOpen: (value: boolean) => void;
};

export default function Header({ open, setOpen }: HeaderProps) {
  return (
    <header className="h-14 flex items-center justify-between px-6 border-b border-white/10 bg-black/40 backdrop-blur">
      <button
        type="button"
        onClick={() => setOpen(!open)}
        className="inline-flex items-center justify-center w-9 h-9 rounded-lg border border-white/15 bg-black/40 hover:bg-white/10 text-zinc-200"
      >
        <Menu className="w-4 h-4" />
      </button>

      <div className="text-xs font-medium tracking-[0.25em] text-zinc-400 uppercase">
        Multi-Agent Hedge Fund Simulator
      </div>

      <div className="w-24" />
    </header>
  );
}
type SidebarProps = {
  open: boolean;
};

export default function Sidebar({ open }: SidebarProps) {
  return (
    <aside
      className={`h-full bg-black/40 border-r border-white/10 transition-all duration-300 overflow-hidden ${
        open ? "w-64" : "w-0 md:w-16"
      }`}
    >
      <div className="h-full flex flex-col">
        <div className="p-4 text-xs font-semibold tracking-[0.2em] text-zinc-400">
          DESKSPLIT
        </div>

        <nav className="flex-1 px-3 space-y-2 text-sm text-zinc-300">
          <div className="px-3 py-2 rounded-lg bg-white/5 border border-white/10">
            Agents
          </div>
          <div className="px-3 py-2 rounded-lg hover:bg-white/5 transition">
            Sessions
          </div>
          <div className="px-3 py-2 rounded-lg hover:bg-white/5 transition">
            Scenarios
          </div>
        </nav>
      </div>
    </aside>
  );
}
export default function Home() {
  return (
    <div className="text-white">
      <h1 className="text-3xl font-bold">DeskSplit</h1>
      <p className="mt-4 text-zinc-400">Welcome to the multi-agent hedge fund simulator.</p>
    </div>
  );
}
npm run dev

