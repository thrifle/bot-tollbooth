# bot-tollbooth

**Serve AI training crawlers an HTTP 402 with your licensing terms instead of your content.**

Two nginx config files. No dependencies, no modules, no sidecar. A tolled crawler gets a price and a contact address; search engines and AI answer engines are untouched.

```
$ curl -A "ClaudeBot/1.0" https://example.com/some-page
402 Payment Required. Automated bulk access to this site's data requires a
license. Contact: data@example.com. Machine-readable index: https://example.com/llms.txt
```

---

## Why 402 instead of 403

A `403 Forbidden` says *no*. A `402 Payment Required` says *not for free, and here's how* — same protection, but it states terms, names a price, and leaves a door open. It costs nothing extra and it puts your licensing offer in front of the one party that decided your data was worth taking.

It also creates a record. Every tolled request is logged on both sides as a refusal of consent plus an offer of terms — which is a materially different position to be in than silence, if the licensing landscape keeps moving.

Industry context, if you want the numbers: Cloudflare reports AI crawlers are now a majority of crawler traffic, with crawl-to-referral ratios running from roughly 100:1 into the tens of thousands to one. Most sites are paying to serve a corpus they'll never be credited in.

**402 is a price tag, not a card reader.** Nothing here collects money — see [Actually getting paid](#actually-getting-paid).

## The one distinction that matters

> **Every major AI company runs two kinds of bot. Block by bot name, never by vendor.**

| These send you people — **keep them open** | These take a copy — **toll or block** |
|---|---|
| `Googlebot`, `bingbot`, `Applebot` — search indexing | `GPTBot` — OpenAI model training |
| `ChatGPT-User`, `OAI-SearchBot` — fetch live, cite you | `ClaudeBot` — Anthropic model training |
| `Claude-User`, `Claude-SearchBot` | `meta-externalagent` — Meta model training |
| `PerplexityBot`, `Perplexity-User` | `Amazonbot`, `Bytespider`, `CCBot`, `PetalBot` |
| `DuckAssistBot`, `facebookexternalhit` | Unnamed headless browsers on rotating cloud IPs |

`GPTBot` and `ChatGPT-User` are both OpenAI. `ClaudeBot` and `Claude-User` are both Anthropic. One trains, one serves a person who is waiting. **Blocking a vendor wholesale kills the half that sends you readers** — which is the mistake this repo exists to help you avoid.

Whether to toll `GPTBot` and `ClaudeBot` specifically is a judgement call, not a default. They give you nothing today; they may seed familiarity with your brand in tomorrow's models. Pick deliberately.

## Install

```bash
sudo curl -o /etc/nginx/conf.d/tollbooth-map.conf \
  https://raw.githubusercontent.com/thrifle/bot-tollbooth/main/tollbooth-map.conf
sudo curl -o /etc/nginx/snippets/tollbooth.conf \
  https://raw.githubusercontent.com/thrifle/bot-tollbooth/main/tollbooth.conf
```

Edit `tollbooth.conf` — change the contact address and terms URL to yours.

Include the snippet inside every `server { }` block you want tolled, near the top:

```nginx
server {
    server_name example.com;
    include snippets/tollbooth.conf;
    # ... the rest of your config
}
```

Then:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## Verify

Replace `example.com` with your domain.

```bash
# a tolled bot gets the 402
curl -s -o /dev/null -w "%{http_code}\n" -A "ClaudeBot/1.0" https://example.com/

# ...but can still read your terms
curl -s -o /dev/null -w "%{http_code}\n" -A "ClaudeBot/1.0" https://example.com/robots.txt

# an answer engine is untouched (this MUST stay 200)
curl -s -o /dev/null -w "%{http_code}\n" -A "ChatGPT-User/1.0" https://example.com/

# a browser is untouched
curl -s -o /dev/null -w "%{http_code}\n" https://example.com/

# see the message yourself, in a browser
open https://example.com/402-preview
```

Expected: `402`, `200`, `200`, `200`.

If you sit behind a CDN that verifies bot identity, a spoofed user-agent from your own machine may be rejected before it reaches nginx. Test against your origin directly, or read your access logs.

## Customize

**Toll another bot** — one line in `tollbooth-map.conf`:

```nginx
"~*SomeBot"   1;
```

Keep patterns narrow. `"~*Claude"` would also match `Claude-User`, a bot you want.

**Change the message** — edit the `return 402 "..."` string in `tollbooth.conf`. Point it at a real page describing what you license and what it costs. A wall with no destination converts nobody.

**Add a free path** — anything a crawler needs in order to learn your rules belongs in `$tb_free`.

**Remove the preview** — delete the `$tb_demo` map and the `"0:0:1"` line.

## Gotchas

Both of these cost real time to diagnose. They are why this repo exists as files rather than a blog snippet.

**1. `default_type` is not optional.** nginx's global default is `application/octet-stream`. If your site also sends `X-Content-Type-Options: nosniff` (it should), browsers refuse to render the 402 body — you get `ERR_INVALID_RESPONSE` and it looks like the site is broken. `default_type` can't go inside an `if{}`, so it sits at server scope in the snippet. Don't remove it.

**2. Never leave backup files in `sites-enabled/`.** That directory is globbed without a `*.conf` filter, so `mysite.bak` is loaded as a live server block. You get "conflicting server name" warnings and unpredictable routing. Back up somewhere else.

## What this is not

- **Not a payment processor.** It states a price; it cannot take one.
- **Not a security boundary.** It's a policy layer keyed on a self-reported user-agent. Anything determined to lie will lie. It stops the honest bulk consumers, which is most of the volume.
- **Not a substitute for locking your origin.** If your server answers direct-IP traffic, every rule here can be bypassed by skipping your CDN. Allowlist your CDN's ranges and deny the rest.
- **Not a replacement for robots.txt.** Do both. Reputable training crawlers honor robots.txt and will stop knocking; this catches the ones that don't.

## Actually getting paid

The wall is leverage, not revenue. Payment needs rails:

- **[Cloudflare Pay Per Crawl](https://www.cloudflare.com/paypercrawl/)** — set a per-request price; Cloudflare bills AI companies on its rails and pays you out. Beta, waitlisted.
- **[TollBit](https://tollbit.com/)** — a bot paywall and marketplace with AI buyers already paying; publishers set their own rates.
- **[ProRata / Gist](https://prorata.ai/)** — revenue share when your licensed content is used to build an AI answer, with attribution.
- **Direct licensing** — a real rate card on a real page, pitched outbound. One signed deal beats a year of per-crawl pennies.
- **Your citations.** The answer engines you left open send readers and name you in answers. Protect that channel above all of this.

## Contributing

Issues and PRs welcome — especially Caddy, Apache, and Traefik ports, and corrections to the bot lists as vendors add or rename crawlers.

Provided as-is under the MIT license. No support promised: read the config before you deploy it, and test on your own stack.

---

Built at [Thrifle](https://thrifle.com) after an audit of two weeks of origin logs showed the crawlers taking the most were the ones returning the least.
