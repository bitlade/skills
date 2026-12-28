# Checkout popup (Bitlade.open)

Default is a redirect to `invoice.checkout_url`. To keep the customer on the page, load the script and open the popup with an invoice created by YOUR server.

```html
<script src="https://pay.bitlade.com/embed.js" defer></script>
<button id="pay">Pay with crypto</button>
<script>
document.getElementById("pay").addEventListener("click", async () => {
  // your server endpoint creates the invoice with the secret key and returns { invoiceId }
  const r = await fetch("/api/bitlade/checkout", { method: "POST", headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ orderId }) });
  const { invoiceId } = await r.json();
  Bitlade.open({
    invoiceId,                                   // or url: checkout_url / "https://pay.bitlade.com/l/<slug>"
    onPaid(e) { location.href = "/orders/" + orderId; },   // UI only; e = { type, invoiceId, status }
    onClose(e) { /* e.reason: closed|backdrop|escape|api|replaced; re-check the order on YOUR server */ },
  });
});
</script>
```
Options: `invoiceId` or `url` (must be a `https://pay.bitlade.com/i/...` checkout or `/l/...` payment link), `locale`, and callbacks `onReady(e)`, `onStatus(e)`, `onPaid(e)`, `onExpired(e)` with `e = { type, invoiceId, status }`, plus `onClose({ reason, status, invoiceId })`. `Bitlade.open()` returns `{ close() }`; `Bitlade.close()` also works.
No-JS-code buttons: `<button data-bitlade-invoice="inv_...">Pay</button>` or `<a data-bitlade-url="https://pay.bitlade.com/l/<slug>">Pay</a>` once the script is on the page.

Rules
- `onPaid` is UI only. Fulfil the order ONLY from the verified webhook.
- The page receives only the invoice id or checkout_url, never the API key.
- If the script fails to load (blocked, offline), fall back to `location.href = checkoutUrl`.

## React / Next.js
```tsx
"use client";
import Script from "next/script";             // plain React: append the <script> once in a useEffect
declare global { interface Window { Bitlade?: { open(o: { invoiceId?: string; url?: string;
  locale?: string; onPaid?: (e: { type: string; invoiceId: string | null; status: string | null }) => void;
  onClose?: (e: { reason: string; status: string | null; invoiceId: string | null }) => void }): { close(): void }; close(): void } } }

export function PayWithCrypto({ orderId }: { orderId: string }) {
  async function pay() {
    const r = await fetch("/api/bitlade/checkout", { method: "POST", headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ orderId }) });
    const { invoiceId, checkoutUrl } = await r.json();
    if (!window.Bitlade) { location.href = checkoutUrl; return; }
    window.Bitlade.open({ invoiceId, onPaid: () => (location.href = `/orders/${orderId}`) });
  }
  return (<><Script src="https://pay.bitlade.com/embed.js" strategy="afterInteractive" />
    <button onClick={pay}>Pay with crypto</button></>);
}
```
Vue/Svelte: same idea, load the script once (in `onMounted` / `onMount` or the HTML head) and call `window.Bitlade.open` in the click handler.

Always use `embed.js` rather than a hand-made iframe: it sets the origin handshake and sandbox the checkout needs.

Always load it from `https://pay.bitlade.com/embed.js`. Never copy, self-host, bundle or pin the file (no `integrity` hash): updates and new payment options reach the site only through this address. If the site has a Content-Security-Policy, allow `https://pay.bitlade.com` in `script-src` and `frame-src`.
