# 3DOS Manufacturing connector

Get instant prices for custom 3D-printed parts from inside Claude, ChatGPT and other AI assistants.
Upload STL, 3MF or OBJ files, check that each part can be made, and get a priced quote from 3DOS
without leaving the chat.

**Documentation site:** https://shubham-3dos.github.io/3dos-manufacturing/

**Connector address:** `https://mcp.3dos.io/mcp`

## Connect

| App | How |
|---|---|
| Claude (web, desktop, mobile) | Settings → Connectors → **Add custom connector** → `https://mcp.3dos.io/mcp`, then **Connect** and sign in. Once the connector is listed in the Claude directory, search for **3DOS Manufacturing** instead. |
| Claude Code | `claude mcp add --transport http 3dos https://mcp.3dos.io/mcp`, then run `/mcp` and sign in. |
| ChatGPT | Settings → Apps & Connectors → add a custom connector with the same address (developer mode). |
| Other MCP clients | Any client that supports remote MCP servers over Streamable HTTP with OAuth 2.1. |

## Sign in

The connector uses your 3DOS account, through `accounts.3dos.io`. Sign in with Google or with a code
sent to your email; there are no passwords. If you already use the 3DOS dashboard, use the same email
and you keep the same account. New users get an account the first time they sign in.

You are asked once to allow the app to get quotes for you. Your account page is
https://accounts.3dos.io/account; to remove the connection, disconnect it in your AI app's connector settings.

## What you can ask

- "What can 3DOS make?"
- "Quote 20 of this bracket in black PLA, shipping to San Francisco 94103." (attach the file)
- "Is this part printable? The walls look thin."
- "Price it in SLA resin instead, and compare the delivery times."

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `list_products` | Lists what 3DOS can make and the file types each product accepts | No (read-only) |
| `get_product_options` | Lists the options for a product (process, material, colour, finish) and the values allowed for each | No (read-only) |
| `parse_request` | Starts a quote request from the parts, options, quantity and shipping address | Creates a quote request |
| `upload_files` | Opens a private upload screen in the chat for the part files, or gives a private upload link | Creates an upload link |
| `check_feasibility` | Checks each part's size, wall thickness and printability, and explains any problem | Records the check |
| `get_quote` | Prices the request: price per part, quantity, shipping options, delivery time | Creates a quote |

No tool places an order, takes a payment or deletes anything.

## Quotes, orders and shipping

- Quotes are in US dollars, before tax, and are valid for 7 days. A quote places no order.
- Ordering and payment happen on the 3DOS upload screen, never inside a tool.
- Standard shipping is a flat $15. Standard shipping is free in the United States on orders of $50 or more
  before shipping. Express shipping is always charged.
- Orders are confirmed when the 3DOS team accepts them.

## Privacy and data

- **What the connector receives:** the part files you upload, the options and quantities you choose,
  the shipping address you give for a quote, and your account email from sign-in.
- **What it does not receive:** your chat history, Claude's memory, or any other files.
- **Use:** only to check, price and make your parts and to contact you about your quote or order.
- **Sharing:** only with those who make, ship or take payment for your order (payment is handled by Stripe),
  as the privacy policy describes.
- **Retention and deletion:** ask support (below) to delete your files or account.

The full policy is at https://3dos.io/legal/privacy-policy.

## Support

- Email: dev@3dos.io
- Website: https://3dos.io

## Troubleshooting

| Problem | What to do |
|---|---|
| "Not open yet" after signing in | Sign-in is open to everyone; try again, or contact support with the email you used. |
| The upload screen doesn't appear | Ask Claude for an upload link instead. |
| A part is refused | The reply says why (for example walls too thin or the part too large); change the file or the options and check again. |
| Sign-in page expired | Sign-in pages are valid for a few minutes; start the connection again. |
