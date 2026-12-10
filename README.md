# Public service foundation

An accessible monorepo starter based on an audit of a high-traffic booking service. Demo data only; not affiliated with IRCTC.

## Run (Node 22)
    npm install
    npm run dev        # client :5173, API :3001

## Check
    npm run lint && npm run typecheck && npm run build
    npx playwright install chromium && npm test

'client/' : React UI,
'server/' : Express API, 
'tests/'  : Playwright and axe,
'docs/'   : audit report.
