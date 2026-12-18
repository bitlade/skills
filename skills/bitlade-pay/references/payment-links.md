# Payment links (no code)

For users with no website, or who only need "a link to pay me".
1. app.bitlade.com > Payment links > New link: name, fixed amount or empty (customer types it), currency (any from `/v1/currencies`), optional coins and redirect URL.
2. Share `https://pay.bitlade.com/l/<slug>`: chat, email, `<a href>` button, QR code. Each visit creates its own invoice.
3. Optional popup on a site: `<script src="https://pay.bitlade.com/embed.js" defer></script>` then `Bitlade.open({ url: "https://pay.bitlade.com/l/<slug>" })`, or simply `<a href="https://pay.bitlade.com/l/<slug>" data-bitlade-url="https://pay.bitlade.com/l/<slug>">Pay with crypto</a>` (plain link if the script is blocked).
4. Webhooks fire the same as for API invoices (`data.order_id` is null; use `data.id`, `data.metadata`).
Public endpoints used by the checkout (you normally never call them): `GET /v1/public/links/{slug}`, `POST /v1/public/links/{slug}/invoices {amount?, customer_email?}`.
Make test links with the console in Test mode.
