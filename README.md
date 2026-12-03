# My Khata

- `index.html` + `script.js` + `cloud.js` : Shop Owner khata app (login, sync, offline).
- `store.html` : Shop Owner online store (store profile, product photos/categories, customer orders). Same login as the khata app.
- `customer.html` : Customer Portal (register/login, location, nearby shops, search, cart, orders). No AI, no ads.
- `supabase_customer_portal.sql` : run once in Supabase SQL Editor (new tables, RLS, order/stock functions).
- `cloud.js` pushes the inventory to the customer store after every sync (`sync_shop_products`).
