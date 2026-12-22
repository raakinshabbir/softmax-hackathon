# Kestrel Kids Safety

**A full-stack ski school app that coordinates check-in, missing-child response, and authorized pickup across five roles.** Built by Team 2 for the Softmax Hackathon.

What happens if a parent presents a valid pickup pass while ski patrol is still looking for their child? Kestrel Kids blocks the release, directs the front desk to call patrol, and keeps the incident open for responders. The same rule applies whether staff scan a QR code or look up the child manually.

[Run the demo](#run-the-demo) · [Explore the service layer](lib/services/mock.ts) · [Browse Playwright scenarios](tests/scenarios) · [Read the product spec](SPEC.md)

## Follow a lesson day

The demo uses fictional families. Sign out and switch accounts between steps to see how each decision affects the next person.

| Role | Try it with Ava Shah in Group 14 |
| --- | --- |
| [Parent](app/parent) · Priya Shah | Complete Ava’s missing medical information and generate a pickup pass for an authorized adult. |
| [Front desk](app/desk) · Casey Morgan | Check Ava in and record her bib number and clothing. |
| [Instructor](app/instructor) · Jordan Lee | Open the Group 14 roster, review safety alerts, and report Ava missing with a last-seen time and location. |
| [Ski patrol](app/patrol) · Rob Fournier | Open the incident packet and review the information available to responders. Switch back to the desk to see the pickup block while the incident is open. |
| [Admin](app/admin) · Hana Sato | Review the audit log for the incident packet access and check which families still have incomplete profiles. |

Staff can also send group announcements, reply privately, and track who has viewed or acknowledged an emergency alert.

## Engineering decisions

**Next.js App Router · React · TypeScript · Tailwind CSS · Piezas · Playwright**

- **Role and assignment checks.** The [session layer](lib/session.ts) derives identity and role on the server. The [service layer](lib/services/mock.ts) checks relationships too, so an instructor can report a child missing only for an assigned group.
- **Single-use QR passes.** The app generates codes with `qrcode` and scans them with ZXing. At redemption, the server checks expiration, prior use, attendance, and open incidents. Pickup also requires an active authorized adult and staff confirmation of a photo ID check.
- **Time-limited access to sensitive details.** Opening a patrol packet creates an audit event. Closing the incident preserves its timeline while removing medical details and emergency contacts from the packet.
- **Shared business rules across two data sources.** The [service adapter](lib/services/index.ts) runs the same decisions against in-memory fixtures and Piezas records. In Piezas mode, it serializes reads and writes within each server process and [persists only changed records](lib/services/piezas-store.ts).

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

Open [localhost:3000](http://localhost:3000) and sign in as Priya Shah using the credentials printed in your terminal. Restart the development server to reset the demo. Keep credentials private and use fictional data only.

## Verification

Run these checks from the repository root with the demo `.env` in place. The Playwright commands below use a separate development server on port 3100 and enable fixture resets for that test process.

```sh
npm run typecheck
npx playwright install chromium
KESTREL_DATA=mock KESTREL_TEST_RESET=1 npm run test:unit
KESTREL_DATA=mock KESTREL_TEST_RESET=1 npm run test:frontend
```

In PowerShell, set `$env:KESTREL_DATA = "mock"` and `$env:KESTREL_TEST_RESET = "1"` on separate lines, then run `npm run test:unit` and `npm run test:frontend`.

The [frontend checks](tests/frontend.spec.ts) cover phone layout, touch target sizes, and sign-in summaries for all five roles. The [scenario suite](tests/scenarios) covers cross-role workflows.
