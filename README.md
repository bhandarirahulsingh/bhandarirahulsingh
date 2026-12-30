# Rahul Singh Bhandari

I'm a full-stack developer studying at Graphic Era Hill University. I work with React, TypeScript, Node.js and Python. I'm looking for an **entry-level full-stack or backend role**.

## Selected projects

| Project | What it does | Explore the code |
| --- | --- | --- |
| [ShopFlow](https://github.com/bhandarirahulsingh/Shopflow) | An e-commerce API that updates stock, creates an order and clears the cart in one PostgreSQL transaction. | [Checkout](https://github.com/bhandarirahulsingh/Shopflow/blob/main/src/modules/order/order.service.ts) · [Inventory locking](https://github.com/bhandarirahulsingh/Shopflow/blob/main/src/modules/inventory/inventory.service.ts) |
| [AlgoPilot](https://github.com/bhandarirahulsingh/Algopilot) | A React workspace for browsing coding problems, reading examples and editing solutions. | [Practice editor](https://github.com/bhandarirahulsingh/Algopilot/blob/main/client/src/pages/CodingPractice.jsx) · [Express API](https://github.com/bhandarirahulsingh/Algopilot/blob/main/server/index.js) |
| [JobHub](https://github.com/bhandarirahulsingh/Jobhub) | A Flask and MySQL job portal where candidates track applications and recruiters review applicants. | [Job search](https://github.com/bhandarirahulsingh/Jobhub/blob/main/backend/routes/jobs.py) · [Applications](https://github.com/bhandarirahulsingh/Jobhub/blob/main/backend/routes/applications.py) |
| [Shortest Path Finder](https://github.com/bhandarirahulsingh/Shortest-Path-Finder-) | An interactive city map that draws the shortest route between two points using weighted graph data. | [Python routing](https://github.com/bhandarirahulsingh/Shortest-Path-Finder-/blob/main/app.py) · [Canvas rendering](https://github.com/bhandarirahulsingh/Shortest-Path-Finder-/blob/main/script.js) |

## A backend problem I like

What happens when two people try to buy the last item at the same time? In [ShopFlow](https://github.com/bhandarirahulsingh/Shopflow/blob/main/src/modules/inventory/inventory.service.ts), the inventory service locks the relevant rows with `SELECT ... FOR UPDATE`. The second checkout waits for the first transaction to finish before checking the remaining stock.
