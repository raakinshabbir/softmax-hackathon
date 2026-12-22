# Kestrel Kids Safety ⛷️

**A ski school safety app built by Team 2 at the Softmax Hackathon.** Follow one skier from the family portal to the front desk, with a detour to ski patrol.

[![What if a skier goes missing? Watch the 44-second Kestrel Kids demo](docs/demo/alpine-cover.jpg)](docs/demo/Kestrel-Kids-Alpine.mp4)

**[▶ Watch the 44-second demo](docs/demo/Kestrel-Kids-Alpine.mp4)** · [Download MP4](https://github.com/raakinshabbir/softmax-hackathon/raw/refs/heads/main/docs/demo/Kestrel-Kids-Alpine.mp4) · [Open the live app](https://kestrel-kids-safety.apps.piezas.ai/) · [Run locally](#run-the-demo)

The video uses fictional records and a sample pass. The live app requires a demo account. You can try all five roles locally without a Piezas key.

## One skier, five roles, one tough call

Ava is eight. She skis with Group 14, has a peanut allergy, and carries an EpiPen in her backpack. Her instructor needs those last two details in seconds. The front desk needs to know who can take her home.

**Now imagine Ava’s parent arrives with a valid QR pass while patrol is still looking for her.**

> **Release blocked: call patrol.**

That’s the response the server returns. Scanning a pass and looking up Ava by hand both lead to the same decision. An open incident stops pickup.

| On the mountain | What each person can do |
| --- | --- |
| [Parent · Priya](app/parent) | Update Ava’s medical details, choose authorized adults and issue a lesson pass. |
| [Instructor · Jordan](app/instructor) | See safety alerts for Group 14. If Ava goes missing, radio patrol first, then record where and when she was last seen. |
| [Ski patrol · Rob](app/patrol) | Open Ava’s incident packet, review emergency contacts and document the response. |
| [Front desk · Casey](app/desk) | Check photo ID, verify pickup authorization and record a release or denial. |
| [Admin · Hana](app/admin) | Spot incomplete profiles, manage lesson groups and review who opened an incident packet. |

## Under the hood

**Next.js App Router · React · TypeScript · Tailwind CSS · Piezas · Playwright**

- **What if an instructor guesses another child’s URL?** The [server session](lib/session.ts) establishes identity. The [service layer](lib/services/mock.ts) also checks the instructor’s assignment for that lesson day.
- **What if a parent removes an adult after issuing a pass?** The desk scans the QR code with ZXing. At redemption, the server rechecks the active pickup list, pass expiry, prior use, attendance, open incidents and staff confirmation of a photo ID check.
- **What happens when patrol closes a case?** The timeline stays available. Medical details and emergency contacts disappear from the incident packet. Opening the packet creates an audit event.
- **How does the local demo stay consistent with the hosted app?** Both use the [same business rules](lib/services/index.ts). In Piezas mode, the server queues operations within each process and [writes back only changed records](lib/services/piezas-store.ts).

[Product spec](SPEC.md) · [Service contract](lib/services/contract.ts) · [End-to-end scenarios](tests/scenarios)

## Run the demo

Use Node.js 24 and npm. Local development runs entirely in memory with the settings below. No Piezas account or API key is required.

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

Open [localhost:3000](http://localhost:3000) and sign in as Priya Shah using the credentials printed in your terminal. Switch accounts to follow Ava through Group 14 with Jordan Lee. Restart the development server to reset the demo. Keep credentials private and use fictional data only.

## Run the checks

Run these checks from the repository root with the demo `.env` in place. The Playwright commands below use a separate development server on port 3100 and enable fixture resets for that test process.

```sh
npm run typecheck
npx playwright install chromium
KESTREL_DATA=mock KESTREL_TEST_RESET=1 npm run test:unit
KESTREL_DATA=mock KESTREL_TEST_RESET=1 npm run test:frontend
```

In PowerShell, set `$env:KESTREL_DATA = "mock"` and `$env:KESTREL_TEST_RESET = "1"` on separate lines, then run `npm run test:unit` and `npm run test:frontend`.

The [frontend checks](tests/frontend.spec.ts) cover phone layout, touch target sizes, and sign-in summaries for all five roles. The [scenario suite](tests/scenarios) covers cross-role workflows.
