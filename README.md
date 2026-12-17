# ARENA | آرنا

[Master development prompt and product brief](ARENA.md) · [Storefront](main-site/README.md) · [Administration](admin-panel/README.md) · [Backend](backend/README.md) · [Artwork and prompts](main-site/ARTWORK.md)

## Local preview

The three folders are independent Git repositories. Run Git commands from inside [main-site](https://github.com/MrDiOXiD/ARENA-main-site), [admin-panel](https://github.com/MrDiOXiD/ARENA-admin-panel) or [backend](https://github.com/MrDiOXiD/ARENA-backend). To recreate this layout, clone each repository into the corresponding folder under the workspace root.

```sh
git clone https://github.com/MrDiOXiD/ARENA-main-site.git main-site
git clone https://github.com/MrDiOXiD/ARENA-admin-panel.git admin-panel
git clone https://github.com/MrDiOXiD/ARENA-backend.git backend
```

| App | URL | What to try |
| --- | --- | --- |
| Storefront | [Home](http://127.0.0.1:3000) | Choose a console, browse games, products and articles |
| Package builder | [Build a package](http://127.0.0.1:3000/builder) | Change free storage, add games and save a verified selection |
| Repair studio | [Controller](http://127.0.0.1:3000/services/controller) · [Console](http://127.0.0.1:3000/services/console) | Select parts, compare estimated costs and submit one inquiry for several devices |
| Repair management | [Visual editor](http://127.0.0.1:3001/#repairs/visual) · [Inbox](http://127.0.0.1:3001/#repairs/inbox) | Set fees and availability, review files and check the customer's preferred contact method |
| Admin panel | [Dashboard](http://127.0.0.1:3001) | Monitor orders and inventory, manage customers, pricing and website content |
| Backend | [API documentation](http://127.0.0.1:4000/docs) | Inspect the local NestJS API |

Use the exact 127.0.0.1 URLs above. Mutations check the configured browser origin. Sign up as a customer with a test email and a password of at least ten characters. Local admin credentials are in the ignored `backend/.env` file under `SEED_ADMIN_EMAIL` and `SEED_ADMIN_PASSWORD`. Keep that file private.

The [product brief](ARENA.md) describes the longer-term scope. The six fictional games, six products, sizes, compatibility rules, prices and hours are demonstration data. The street address was supplied by the owner. The mark is a separate vector interpretation of the supplied controller silhouette. The reference JPEG is unchanged.

## Restart this workspace

Use Node.js 24 and PostgreSQL. This computer has an isolated development cluster in `backend/.local/data` on port 55432. It is separate from the existing PostgreSQL service. From the repository root in PowerShell, check its status and start it if stopped.

```powershell
$pg = 'C:\Program Files\PostgreSQL\18\bin\pg_ctl.exe'
& $pg -D "$PWD\backend\.local\data" status
if ($LASTEXITCODE -eq 3) {
  & $pg -D "$PWD\backend\.local\data" -l "$PWD\backend\.local\postgres.log" -o "-h 127.0.0.1 -p 55432" -w start
}
```

If apps are already running, open their URLs. Otherwise run each command from the root in its own terminal, with the backend first.

```powershell
npm.cmd --prefix backend run dev
npm.cmd --prefix main-site run dev
npm.cmd --prefix admin-panel run dev
```

For a fresh clone, run `npm ci` in each application, then follow [database setup](backend/README.md). Local credentials and data are excluded from Git. Stop the foreground apps with Ctrl+C. To stop only the isolated database after stopping the API, run `& $pg -D "$PWD\backend\.local\data" -m fast -w stop`.

## Architecture

```mermaid
flowchart LR
  Customer --> Store[Next.js main-site]
  Staff --> Admin[Next.js admin-panel]
  Store -->|server rendering and same-origin API| API[NestJS]
  Admin -->|admin API| API
  API -->|Prisma| DB[(PostgreSQL)]
```

The catalog stores game releases per console model. Each release has a size and separately versioned prices and availability for each installation method. The customer sends offer IDs, free space and the total they saw. The server checks availability, compatibility, space and the current total, then saves a snapshot under the signed-in customer. A saved package is a draft. The customer can submit it or a shopping cart as a separate in-person pickup order. The API rechecks prices and stock, applies a valid discount and saves the order. The customer can see status updates and support replies in their account.

## Management

- [مدیریت تعمیرات](http://127.0.0.1:3001/#repairs) includes model templates, visual part selection, symptoms, service pricing, bundles, private inquiries and estimates over time. **All seeded repair prices are samples.** Replace them under [تعرفه تعمیرات](http://127.0.0.1:3001/#repairs/rates) and clear the sample flag on each approved rate. Inquiries have no payment or automated messaging.
- [Products](http://127.0.0.1:3001/#products) and [customers](http://127.0.0.1:3001/#users) support creation, editing, search, filters, exports and bulk status changes. Archive products or suspend accounts to preserve order history.
- [Orders](http://127.0.0.1:3001/#orders) and [support](http://127.0.0.1:3001/#tickets) are shared with the customer account. Cancellation restores quantities and coupon usage. Delivery status is independent of payment.
- [Reports](http://127.0.0.1:3001/#reports) show order counts and values, discounts and delivered quantities over 7, 30 or 90 days. The activity log records individual changes.
- Edit homepage copy, imagery, contact details, article publication and SEO from the panel. See the [admin guide](admin-panel/README.md) for workflows and limits.

## Scope still open

- Verify SMS.ir, Google, Zibal, Snapp and Arvan Cloud contracts and merchant access before activating integrations. Formal email verification and recovery, admin MFA and further security review also remain.
- Online payment, wallet funding, delivery quotes and invoices remain planned. Checkout currently records unpaid pickup requests. Use demonstration data. Public uploads are converted to WebP and stored in PostgreSQL during development.
- Replace fixtures, provide approved media and verified contact details, set the canonical site URL, review Persian content and validate accessibility, SEO and performance against the brief before release.
- The initial design assumes full wallet payment or direct Zibal checkout, a contact action for selling consoles, and Snapp quotes for outbound delivery. The owner has not specified split payments, referral rewards, inbound courier collection or automated refunds. No such flows are active.

No deployment files or club booking system are included.
