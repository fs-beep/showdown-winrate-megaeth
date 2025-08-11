# Showdown Winrate Checker (Next.js + Tailwind + batching)

- Looks like the canvas UI (Tailwind + framer-motion + lucide-react).
- Serverless API resolves dates -> block numbers and fetches logs in 100k chunks.
- UI lets you tune batch size (1–8) and delay per batch (ms).

## Local Dev
```bash
npm i
npm run dev
# open http://localhost:3000
```

## Deploy on Vercel
1) Push these files to a GitHub repo at the **repo root** (don't commit the .zip).
2) Vercel → New Project → Import the repo (Next.js auto-detected). Node version: `engines.node = 20.x`.
3) Optional Env vars:
   - `RPC_URL = https://carrot.megaeth.com/rpc`
   - `CONTRACT_ADDRESS = 0xae2afe4d192127e6617cfa638a94384b53facec1`
4) Deploy.
