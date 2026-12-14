# v0 Instructions

A guard-rail instructions file for building apps with [v0](https://v0.app) (it also works with Lovable, Bolt, Cursor and Claude Code).

It stops the AI from rebuilding things from scratch and wasting tokens, and enforces a few hard rules:

- Starts from the latest stable Next.js + shadcn/ui
- Uses the ready-made **Better Auth UI** components instead of building auth
- Installs **Currency Input**, **Tag Input** and **Searchable Select**
- **Every number/money input auto-formats with commas as you type** (1000 becomes 1,000)
- **Every dropdown is searchable**
- Follows the [Premium UI Playbook](https://jb.desishub.com/blog/premium-ui-playbook)

## How to use

1. Download [`INSTRUCTIONS.md`](./INSTRUCTIONS.md).
2. In v0, open your project settings and paste it into the project **Instructions** (or attach it as a file to your first message).
3. Start your first prompt with:

   > Follow INSTRUCTIONS.md exactly. Run Phase 1 first, then build: *(your app idea)*

### Example first prompt

> Follow INSTRUCTIONS.md exactly. Run Phase 1 first. Then build a SACCO app where members can sign in and track their savings, shares, loans and repayments. Currency is UGX with no decimals. Start with a plan of pages and the data model, then build the member dashboard.
