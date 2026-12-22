# Kestrel Kids Safety

We built Kestrel Kids for the Softmax Hackathon to help ski schools manage check-in, medical information and pickup. Parents enter their child’s details once. Instructors see safety alerts for their group, and the front desk can check who’s allowed to take each child home.

[![Kestrel Kids demo, 44 seconds](docs/demo/alpine-cover.jpg)](docs/demo/Kestrel-Kids-Alpine.mp4)

[Download the demo](https://github.com/raakinshabbir/softmax-hackathon/raw/refs/heads/main/docs/demo/Kestrel-Kids-Alpine.mp4) · [Live app](https://kestrel-kids-safety.apps.piezas.ai/) (account required) · [Local setup](#local-setup)

## Demo accounts

The video follows Priya Shah and Jordan Lee. For local passwords, finish the [setup](#local-setup) and run `npm run demo:accounts`. The live app uses separate credentials.

<details>
<summary>All nine demo logins</summary>

| Role | Name | Email |
| --- | --- | --- |
| Parent | Priya Shah | `priya.shah@example.test` |
| Parent | Dana Whitfield | `dana.whitfield@example.test` |
| Parent | Ngozi Okafor | `ngozi.okafor@example.test` |
| Parent | Leila Haddad | `leila.haddad@example.test` |
| Instructor · Group 14 | Jordan Lee | `jordan.lee@example.test` |
| Instructor · Group 9 | Sam Rivera | `sam.rivera@example.test` |
| Front desk | Casey Morgan | `casey.morgan@example.test` |
| Ski patrol | Rob Fournier | `rob.fournier@example.test` |
| Admin | Hana Sato | `hana.sato@example.test` |

</details>

## How pickup works

A parent can issue a single-use QR pass to an authorized adult. The pickup list can change between breakfast and the end of a lesson, so the server checks it again when the desk scans the pass. Staff also have to confirm they checked photo ID.

If an instructor reports a child missing, the server blocks both QR and manual pickup while the incident is open. Ski patrol can review the child’s last known location, medical details and emergency contacts. Closing the incident removes the medical details and contacts from that view but keeps the timeline. Admins can review who accessed the report.

## Implementation

The app uses Next.js, React, TypeScript and Tailwind CSS. Piezas handles accounts and persistent storage.

- [Session handling](lib/session.ts) identifies the signed-in user. The [service layer](lib/services/mock.ts) checks permissions, including which group an instructor is assigned to that day.
- [Local and hosted modes](lib/services/index.ts) share the same pickup and incident rules. The local demo keeps fictional records in memory. The [Piezas adapter](lib/services/piezas-store.ts) writes back only the records that changed.

## Local setup

Use Node.js 24 and npm. No Piezas key is required.

```sh
git clone https://github.com/raakinshabbir/softmax-hackathon.git
cd softmax-hackathon
npm ci
```

Create a file named `.env` in the repository root. Replace the placeholder with a private value of your choice.

```dotenv
KESTREL_DATA=mock
DEMO_ACCOUNT_SECRET=replace-with-your-own-local-secret
```

```sh
npm run demo:accounts
npm run dev
```

Open [localhost:3000](http://localhost:3000) and use the credentials printed in your terminal. Try updating Ava’s allergy information as Priya Shah, then sign in as Jordan Lee to see the change on the Group 14 roster. Restart the dev server to reset the data.

<details>
<summary>Running the tests</summary>

Playwright starts a separate server on port 3100. Use the same `.env` as above.

```sh
npm run typecheck
npx playwright install chromium
KESTREL_DATA=mock KESTREL_TEST_RESET=1 npm run test:unit
KESTREL_DATA=mock KESTREL_TEST_RESET=1 npm run test:frontend
```

In PowerShell, set `$env:KESTREL_DATA = "mock"` and `$env:KESTREL_TEST_RESET = "1"` on separate lines, then run `npm run test:unit` and `npm run test:frontend`.

The [frontend checks](tests/frontend.spec.ts) cover phone layout, touch target sizes, and sign-in summaries for all five roles. The [scenario suite](tests/scenarios) covers cross-role workflows.

</details>

[Product spec](SPEC.md) · [Service contract](lib/services/contract.ts) · [Playwright scenarios](tests/scenarios)
