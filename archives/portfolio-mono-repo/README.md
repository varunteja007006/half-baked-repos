# Portfolio Monorepo

This archived Turborepo contains the previous portfolio, learning apps, and shared shadcn/ui components. The current [portfolio source](https://github.com/varunteja007006/buildio/tree/main/buildio_pro/apps/portfolio) lives in Buildio.

## Run the archived portfolio

Use Node.js 20 or newer and pnpm 10.20.0. From this directory, run:

```sh
pnpm install
pnpm dev:portfolio
```

Use `pnpm dev:learnings` for the learning app. Shared components live in [`packages/ui`](packages/ui/).

Run `pnpm clean:dry` to preview the dependency and build directories the workspace cleanup script would remove.
