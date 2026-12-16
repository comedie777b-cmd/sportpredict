# SportPredict

Run:  ADMIN_PASSWORD=your-strong-password node server.js   (Node 18+, no install needed)
Open: http://localhost:3000  (admin panel: http://localhost:3000/#admin)

Edit the top of server.js: prices, trial days, and PAY_NUMBERS (your real Wave and Orange Money numbers).
Payment flow: member pays -> enters transaction ID -> opens WhatsApp (+221 70 758 94 47) -> you check the money
in your Wave/Orange app -> Admin > Approve -> Premium unlocks instantly.
Deploy on any Node host (Render, Railway, a VPS). Keep data.json backed up. Use HTTPS in production.
