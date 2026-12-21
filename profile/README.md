# VendorCheck

Check a supplier's tax ID and company status against the official register of its country, from code or from an AI agent.

- **20 countries, one answer format:** Poland, Czechia, Romania, Slovakia, Slovenia, Latvia, Lithuania, Estonia, Japan, Australia, Singapore, Hong Kong, Taiwan, Israel, the US, Canada, Brazil, Argentina, Chile and Colombia.
- **Bank accounts:** Polish and Czech answers show whether an account is published for the supplier.
- **Mainland China:** a company-code (USCC) check and a screen against the US UFLPA Entity List.
- **Nightly re-checks** with webhooks when a supplier's status changes.
- **Signed receipts** for every check, which you can verify yourself.

## Libraries

| | Install | Repository |
|---|---|---|
| JavaScript / TypeScript | `npm install github:Eklekta-VendorCheck/vendorcheck-js` | [vendorcheck-js](https://github.com/Eklekta-VendorCheck/vendorcheck-js) |
| Python | `pip install "git+https://github.com/Eklekta-VendorCheck/vendorcheck-python"` | [vendorcheck-python](https://github.com/Eklekta-VendorCheck/vendorcheck-python) |

## AI agents

Remote MCP server: `https://vendorcheck.eklekta.net/mcp`, listed in the official MCP Registry as `net.eklekta.vendorcheck/vendorcheck`. Setup for Claude, Copilot and the OpenAI API: [vendorcheck.eklekta.net/ai-tools/](https://vendorcheck.eklekta.net/ai-tools/).

## Links

- API docs: [vendorcheck.eklekta.net/docs/](https://vendorcheck.eklekta.net/docs/)
- Free account, 100 checks a month: [vendorcheck.eklekta.net/get-key/](https://vendorcheck.eklekta.net/get-key/)
- Country guides: [vendorcheck.eklekta.net/guides/](https://vendorcheck.eklekta.net/guides/)

Eklekta VendorCheck is run by TRM MAGURA (Romania).
