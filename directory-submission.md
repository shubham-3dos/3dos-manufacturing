# Claude Connectors Directory submission: 3DOS Manufacturing

Portal: https://claude.ai/directory/manage → Submit new → MCP connector (draft started 2026-12-17)
Status: steps 1–5 filled; step 6 needs the policy boxes ticked; step 7 (Review and submit) not done.

## Step 1: Source

| Field | Value |
|---|---|
| Server URL | `https://mcp.3dos.io/mcp` |
| Connector | Custom connector "3DOS quotes" in claude.ai (connected; 6 tools, 2 resources) |
| URL configuration | Everyone uses the same URL |
| Authentication requirement | Always required (detected) |
| Authentication method | OAuth sign-in |
| OAuth client | Client ID Metadata Document (detected); the server also supports Dynamic Client Registration |
| Additional request headers | None |
| Setup guide for admins | (left blank, optional) |

Sign-in server: `https://accounts.3dos.io` (Google or emailed code). Google redirect URI: `https://accounts.3dos.io/google/callback`.

## Step 2: Content (tools, read live from the server)

| Tool | Title | Kind |
|---|---|---|
| `list_products` | List 3DOS products | Read-only |
| `get_product_options` | Get a product's options | Read-only |
| `parse_request` | Start a quote request | Write, idempotent |
| `upload_files` | Upload part files | Write, idempotent, MCP App screen |
| `check_feasibility` | Check the parts can be made | Write, idempotent |
| `get_quote` | Price the request | Write |

Fixes made for the review, live in production:
- Every tool has `annotations.title` ([3dos-mcp#10](https://github.com/shubham-3dos/3dos-mcp/pull/10)).
- Server name and title: "3DOS Manufacturing" ([3dos-mcp#10](https://github.com/shubham-3dos/3dos-mcp/pull/10)).
- Tool descriptions only say what each tool does; model guidance moved to the server instructions ([3dos-mcp#11](https://github.com/shubham-3dos/3dos-mcp/pull/11)).

The portal still showed its cached tool list from the first connection. To refresh it: claude.ai Settings → Connectors → disconnect and reconnect, then choose the connector again on step 1.

## Step 3: Listing

| Field | Value |
|---|---|
| Name | 3DOS Manufacturing |
| Slug | `3dos-manufacturing` (locked once in review) |
| One-liner | Instant prices for 3D-printed parts: upload STL, 3MF or OBJ files, check they can be made, and order from 3DOS in the chat. |
| Categories | Commerce & Shopping, Productivity |
| Author name | Shubham Koli - 3DOS |
| Author URL | https://3dos.io |
| Icon URL | https://cdn.prod.website-files.com/6082e25f5b0042c8e09d3661/613cac31956cf30284d440b2_favicon_3dcontrol_systems_256.png (3DOS icon from 3dos.io) |
| Documentation | https://shubham-3dos.github.io/3dos-manufacturing/ (repo: https://github.com/shubham-3dos/3dos-manufacturing, public) |
| Support | dev@3dos.io |
| Privacy policy | https://3dos.io/legal/privacy-policy |

Description:

> 3DOS Manufacturing lets Claude get real manufacturing quotes for custom 3D-printed parts.
>
> Describe what you need and attach your files. Claude lists what 3DOS can make, picks the process, material, colour and finish with you, and opens a secure upload screen for your STL, 3MF or OBJ files. 3DOS checks each part's size, wall thickness and printability, explains any problems in plain words, and returns a firm price per part with shipping and delivery time.
>
> What you can do:
> - See the products, materials and options 3DOS offers
> - Upload part files through a private upload screen
> - Check that parts can be made, with warnings you can act on
> - Get a priced quote with quantity, shipping options and lead time
> - Continue to order on 3DOS when you are ready
>
> Quotes place no order. Orders are confirmed and paid on 3DOS, never inside a tool. Sign in with your 3DOS account (Google or an emailed code); new users get an account on first sign-in.

## Step 4: Test & launch

| Use case | Example prompt |
|---|---|
| Get a price for a 3D-printed part from a file | Quote 20 of this bracket in black PLA, shipping to San Francisco 94103 (with an STL attached) |
| Check whether a part can be printed before ordering | Can 3DOS print this enclosure in SLA resin? The walls look thin. |
| Compare materials, options and delivery times | What materials can 3DOS print in, and how do price and delivery change if I switch this part from PLA to resin? |

| Field | Value |
|---|---|
| Prerequisites | A 3DOS account, created free on first sign-in with Google or an emailed code. No payment details are needed to get quotes. Reviewers can sign in with any email address. |
| Read/write capabilities | Read and write (4 of 6 tools write) |
| Self-tested | Tick only after running every tool in Claude |

## Step 5: Data handling

| Question | Answer |
|---|---|
| API ownership | We own the API (calls our own production APIs) |
| Personal health data | No |
| Sponsored or promoted content | No |

## Step 6: Compliance

| Field | Value |
|---|---|
| Company name | 3DOS, Inc. |
| Company website | https://3dos.io |
| Primary contact | Shubham Koli, dev@3dos.io, CTO |
| Anthropic contact | (blank) |

Company details from 3dos.io: "3DOS INC, 111 Pier Ave Ste 100, Hermosa Beach CA 90254"; the privacy policy names "3DOS, Inc.".

Policy acknowledgements (tick yourself; all checked against the server):
- [ ] Read and understand the MCP Directory developer guidelines
- [ ] Calls our own first-party APIs
- [ ] Does not transfer money, cryptocurrency or other financial assets
- [ ] Does not use AI models to generate images, video or audio
- [ ] Tool descriptions contain no model instructions (true since 3dos-mcp#11)
- [ ] Does not collect conversation data beyond what it needs
- [ ] Public documentation live by the publish date (already live)

Additional notes:

> 3DOS Manufacturing returns quotes for 3D-printed parts. No tool places an order or takes a payment: a quote places no order, and ordering and payment (Stripe) happen on the 3DOS upload screen after the customer reviews the quote and confirms it themselves. Sign-in is our own OAuth 2.1 server at accounts.3dos.io (Google or an emailed code, no passwords); reviewers can sign in with any email address and get a free account. The upload_files tool shows an MCP App screen (text/html;profile=mcp-app) for uploading part files.

## Still to do

- Step 6: tick the 7 policy boxes.
- Step 7: review, then Submit.
- Optional: refresh the cached tool list (see step 2).
- Optional: give the MCP server its own favicon (`mcp.3dos.io/favicon.ico` returns 404; the custom icon URL covers the listing).
- Pending review: the sign-in page redesign, [3dos-accounts#3](https://github.com/shubham-3dos/3dos-accounts/pull/3).
