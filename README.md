# NovaShop AI Customer Support Demo

A small, fictional customer-support webpage demonstrating the TensorPass AI Connect Web Component. Created as an independent portfolio project by GitHub user `Abhaykaushikk`.

## What it includes
- Responsive support landing page
- Expandable FAQ sections
- An embedded `<aiconnect-chat>` component with support-focused instructions
- Explicit boundaries against inventing order status, refunds, or store policies

## Run locally
1. Download or clone the repository.
2. Serve the directory with a local static HTTP server, for example `python -m http.server 8000`.
3. Open `http://localhost:8000` in a browser.
4. Install and connect a supported AI Wallet account to test AI-generated replies. The webpage layout and FAQs work without AI Wallet.

The AI Connect component loads from jsDelivr, so an internet connection is needed. If the chat fails to load, verify the script URL against the current official AI Connect Web Components documentation.

## Limitations
- No order database, payments, refund processing, or customer account access.
- No MCP server. The model sees its system instructions but cannot retrieve live business information.
- NovaShop and its FAQ content are illustrative, not real retailer policies.
- This is a standalone portfolio demo, not a pull request to TensorPass.

## Upstream
- https://github.com/tensorpass/aiconnect
- https://github.com/tensorpass/aiconnect/tree/main/examples/web-components

## Next steps
Validate the component with AI Wallet in a browser. Consider adding a real MCP FAQ tool with tests before proposing any upstream contribution.
