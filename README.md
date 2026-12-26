# CTapi.io MCP server

CT is short for Certificate Transparency, the term used worldwide for recording TLS certificates in public logs ([RFC 6962](https://www.rfc-editor.org/rfc/rfc6962)). CTapi.io takes its name from it: an API for Certificate Transparency.

[CTapi.io](https://ctapi.io) runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server. Connect it to Claude, Cursor, or any client that speaks MCP, and your assistant can query the certificate index itself: which valid certificates a hostname has, from which certificate authority, and when they expire; or which certificate sits behind a fingerprint. You ask; it looks it up; you work with what comes back.

```
https://mcp.ctapi.io/mcp
```

It is the same index and the same account you use on [ctapi.io](https://ctapi.io). What changes is who does the typing.

## Connect

You need a CTapi account. Every account includes the MCP connector on the member allowance; a plan raises the allowance. Plans and allowances are on the [pricing page](https://ctapi.io/pricing).

Every client wants the same two things: the server address above, added as a remote or HTTP connector, and a sign-in. The client opens CTapi in your browser, you sign in and approve the connection once. There is no key to copy and nothing to keep in a configuration file.

### Claude Code

```bash
claude mcp add --transport http ctapi https://mcp.ctapi.io/mcp
```

Then run `/mcp` inside Claude Code to complete the sign-in.

### Claude (web and desktop)

Settings, then Connectors, then *Add custom connector*. Name it CTapi, paste the server address, and follow the sign-in prompt.

### Cursor

Add the server to your MCP settings (`.cursor/mcp.json` in a project, or the global file):

```json
{
  "mcpServers": {
    "ctapi": {
      "url": "https://mcp.ctapi.io/mcp"
    }
  }
}
```

Cursor offers the sign-in when it first connects to the server.

### Other clients

Any client that supports MCP over Streamable HTTP with OAuth sign-in works the same way.

## What your assistant can do

| Tool | The question it answers |
|---|---|
| `lookup_certificates` | The valid certificates of one hostname, or the certificate behind a fingerprint |
| `index_status` | How large and how fresh the index is |
| `account_quota` | How much of your allowance is left |

To list the subdomains of a domain or search hostnames for a keyword, use [DomainKits](https://domainkits.com/tools/subdomains), from the same team.

Every tool is read-only. Nothing the assistant can call changes anything.

The tools describe their own parameters to the client, so your assistant already knows how to call them. Current allowances and limits are on the [pricing page](https://ctapi.io/pricing) and in the [API documentation](https://ctapi.io/docs).

## Things to ask

- "Which certificates have been issued for api.example.com, from which certificate authority, and when does the latest one expire?"
- "Has anyone other than our usual certificate authority issued for www.example.com?"
- "Look up the certificate with this fingerprint, and tell me which names it covers."
- "How much of my allowance is left?"

## Good to know

- **One account, every client.** A laptop, an editor and a server can all be connected at once. They act as the same account, and usage is counted once.
- **Made for conversation.** Results are sized for a conversation, and the [API](https://ctapi.io/docs) covers bulk work.
- **Public data, for security work.** Everything in the index comes from public Certificate Transparency logs: hostnames and certificate metadata such as the issuing certificate authority, dates and fingerprints. The service does not support looking up personal information; queries take a hostname or a fingerprint. It is built for security, brand protection and infrastructure work.
- **What the data means.** The index is built from public Certificate Transparency logs. It tells you which names hold valid certificates, from which certificate authority and since when. Read more in [what Certificate Transparency actually tells you](https://ctapi.io/blog/what-certificate-transparency-actually-tells-you).

## Who makes this

CTapi.io is built on the technology behind [ABTdomain.com](https://abtdomain.com), the domain intelligence platform, and shares its data and tooling with [Domainkits.com](https://domainkits.com), which covers domain search and newly registered domains. Certificate Transparency is one lens on the same picture: names appear in the domain registries, in DNS, and in the certificate logs, and the three sites look at the same names from those three sides.

Open source tools and datasets from the same team are on [github.com/ABTdomain](https://github.com/ABTdomain).

## Support

Questions and problems: [info@lyalpha-gmbh.com](mailto:info@lyalpha-gmbh.com), or open a ticket from the member area.

CTapi.io is operated by Lyalpha GmbH, Düsseldorf, Germany. [Terms](https://ctapi.io/terms) · [Privacy](https://ctapi.io/privacy) · [Imprint](https://ctapi.io/imprint)
