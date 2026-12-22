# Integrate with Pentagon Games

This is the public guide for teams outside Pentagon Games who are building a
site or game that uses Pentagon accounts: sign-in, the player's Points balance,
top-up, and a connected wallet.

You integrate one component, **the Pentagon pill**. You do not build a login
form, a sign-up flow, a password reset or a wallet picker.

**The four steps**

1. Read the rules below and build against them.
2. [Open an integration request](../../issues/new?template=integration-request.yml)
   with your exact site addresses. We reply with your **client id**.
3. Add the pill with that client id and finish your side.
4. Tick the readiness checklist in the same request and write **"Ready for
   approval"**. We then approve your addresses and confirm in the request.
   Sign-in does not work on your site before that confirmation.

Never put a password, key or token in a request. Requests are public.

---

## 1. What your site gets

| You get | How |
|---|---|
| Sign-in and sign-up with a Pentagon account (email link, Telegram, wallet, password) | The pill. Nothing to build. |
| The player's stable account number | `user_id`, from your server (section 5) |
| The player's Points balance | Shown by the pill; also from your server |
| Top-up | `PCConnector.topUp()` opens Pentagon's own top-up page |
| The player's connected wallet, for your own on-chain actions | The pill's wallet (section 6) |

What a partner site does **not** get: the player's password, their full login
session, or the ability to spend their Points. A partner site receives a
**site token**: it lasts 24 hours, is tied to your site, and is read-only.
Spending Points from your game needs a separate agreement; say so in your
request if you need it.

## 2. What to send us (step 2)

Use the [integration request form](../../issues/new?template=integration-request.yml).
We need:

- **Every exact address the pill will run on**, with scheme and host, for
  example `https://play.example.com`. `https://example.com` and
  `https://www.example.com` are two addresses. List staging too. `http://` and
  `localhost` are not accepted.
- **Pages a player returns to after an email sign-in link**, if not your home
  page (for example `/play`). Only listed pages are allowed; others fall back
  to `/`.
- **Whether your server will call Pentagon**, and from which fixed IP
  addresses.
- **Which Pentagon product you build on** (for example the Hexagon City map),
  so its team is included.
- A contact and your target date.

## 3. Add the pill (step 3)

Put the mount where your account button goes, usually the right end of the
header. Use the pinned version exactly as written, with the integrity value.

```html
<div data-pc-connector></div>
<script src="https://pentagon.games/connector/pc-connector-1.1.20.js"
        integrity="sha384-s1v6ZTsxfAn9J3d6LoNzwxFOOUPTpwweLQlZZp4lUXqqk1fDTaZLQerk97mDEKcE"
        crossorigin="anonymous"
        data-client-id="YOUR_CLIENT_ID"
        data-mode="one-button"
        defer></script>
```

- `data-client-id` and `data-mode` go on the **script tag**.
- `data-mode="one-button"` shows one "Login / Connect" button.
- The pill draws itself in an isolated box, so your styles cannot break it.
- If you send a Content-Security-Policy, allow `https://pentagon.games` for
  scripts, and `https://api.account.pentagon.games` and
  `https://rpc.pentagon.games` for connections.
- New pill versions get a new file name. We announce them in this repo's
  releases; a pinned version never changes.

Use the pill from your own buttons:

```js
// "Sign in to play" button. Call it from a real click.
const r = await PCConnector.login()
// r = { ok: true, method, already }  or  { ok: false, reason }

// React to sign-in and sign-out, however they happen.
window.addEventListener('pg:auth', (e) => {
  if (e.detail.ok) startSession(e.detail.token)   // send to YOUR server
  else if (e.detail.signedOut) endSession()
})

PCConnector.state()      // current account and wallet, for your UI
PCConnector.topUp()      // open the top-up page
PCConnector.signOut()    // the only way to sign out
```

## 4. Rules

1. **One sign-in control per page: the pill.** No second "Connect wallet"
   button, no wallet library showing its own list.
2. **No password fields on your site.** Players type Pentagon passwords only
   on pentagon.games.
3. **Identify players by `user_id`.** Never by username, email or wallet
   address. Names change, and one person can have several wallets.
4. **Tokens are read-only for your page.** Never write, edit or delete the
   pill's stored tokens. To sign out, call `PCConnector.signOut()`.
5. **Do not sign the player out of Pentagon because your own server returned
   an error.** Show your own message instead.
6. **Check the token on your server before trusting anything** (section 5). A
   balance or name read only in the browser can be faked.
7. **Points are called "Points".** Show them with the pink Points mark. Never
   show Points as `$PC`, never state an exchange rate between Points and any
   token, and never promise that Points can be cashed out or transferred.
8. **Your own in-game currency needs its own name.** Do not call it Points or
   `$PC`. `$PC` is the real coin of Pentagon Chain.
9. **Inside Telegram**, hide the pill and sign in with Telegram's own data. Ask
   us for that flow in your request.

## 5. On your server

Your page sends the token from `pg:auth` to your server. Your server makes two
calls. Neither needs a key.

**Check the token belongs to your site**

```bash
curl -s -X POST https://api.account.pentagon.games/sso/validate \
  -H "Content-Type: application/json" -d '{"token":"<token>"}'
```

- `200 {"status": true, "client_id": "...", "redirect_uri": "https://..."}`:
  valid. Require that `client_id` is yours and `redirect_uri` is one of your
  addresses. Refuse otherwise.
- `200 {"status": false}` or `403`: not valid or expired. Ask the player to
  sign in again.

**Read the account**

```bash
curl -s -X POST https://api.account.pentagon.games/sso/walletinfo \
  -H "Content-Type: application/json" -d '{"token":"<token>"}'
```

Use these fields from `result`:

| Field | Meaning |
|---|---|
| `user_id` | The account number. Your key for this player. |
| `username` | Display only. It can change. |
| `npc_points` | Points balance. Display only; it can be a few seconds behind after a top-up. |

A status code of 200 only means the request arrived. **Always check
`status` in the body.** `{"status": false, ...}` is a refusal.

Create your own session after these checks and keep the Pentagon token on
your server only as long as you need it. It expires after 24 hours and cannot
be renewed; the player signs in again.

## 6. The player's wallet

Pentagon Chain: chain id `3344`, coin `PC`, RPC `https://rpc.pentagon.games`,
explorer `https://explorer.pentagon.games`. The RPC answers only approved
site addresses; that is part of your approval.

- Use the wallet the player picked in the pill. Do not open your own picker.
- The Pentagon AI wallet works on Pentagon Chain only.
- Never send anything to the account's Points address. Top-up does that.
- If you need the player to sign something for your own contract, ask for it
  only at the moment it is needed, with your own clear text. Never ask a
  player to sign a message that starts with "Logging into Pentagon Games" or
  "Sign up to Pentagon Games".

Details and the code for reusing the pill's wallet:
[Connect to Pentagon](https://blockchainsuperheroes.github.io/pg-identity-docs/connect.html).

## 7. Your game's currency, rewards and referrals

**Your in-game currency is yours, and it is welcome.** A score or coin that
players earn by playing is good for engagement. Three rules:

- Give it its own name and icon. It must not be called `$PC`, `PC` or
  "Points", and must not use their marks. `$PC` is a real coin and "Points"
  is a real paid balance; a counter that looks like either misleads players.
- It has no rate to `$PC` or Points and cannot be exchanged for them.
- It lives in your game. Pentagon does not hold or guarantee it.

**What it can be redeemed for.** Physical rewards, by agreement with us:
co-branded cards, trading card packs, wearables and other merchandise. Pentagon
ships them to the member's saved delivery address, or hands them over at an
event. Your site never collects a postal address; the member enters it once in
their Pentagon account.

**What we want rewarded: real people bringing real people.** Build the reward
ladder around referrals and the quality of the network, more than around time
spent clicking:

- Reward a member for the people they bring in, and reward the people in that
  network too.
- Count quality, not size. A large following can be bots. An invited account
  should count only when it is a real, active person: confirmed email or
  Telegram, real play in your game, and ideally a membership rank.
- Never pay a reward for a sign-up alone. Sign-ups are free to fake.
- Cap what one member can earn from invites, and treat many new accounts from
  one source in a short time as one.

**How referrals work technically.**

- A Pentagon member shares a link to your site ending in `?ref=<their code>`.
  The pill remembers the code and attaches it when the visitor creates their
  account. You build nothing for this; just do not strip `?ref=` from your
  URLs or redirects.
- The referrer is recorded once, at account creation, and never changes.
- Reading invite counts and quality signals (confirmed contact, membership
  rank, linked social accounts) for your players is a server-to-server lookup
  that we enable per partner, limited to your server's IP addresses. Tick it
  in your request. You get counts and yes/no signals keyed by `user_id`, never
  other people's emails or names.

## 8. Ready for approval (step 4)

Tick these in your request, then write **"Ready for approval"**:

- [ ] The pill is the only sign-in and wallet control on every page.
- [ ] No password field anywhere on the site.
- [ ] Players are stored by `user_id`.
- [ ] The server checks every token with `/sso/validate` and compares
      `client_id` and the address.
- [ ] The page never writes or deletes the pill's tokens.
- [ ] Points are shown as "Points", with no rate and no `$PC` label; your own
      currency has its own name.
- [ ] Rewards are not paid for sign-ups alone; invites count only for real, active accounts.
- [ ] The final list of addresses and return pages is in the request.
- [ ] The site is reachable for us to test (give a test login if it is
      private, by direct message, not in the request).

What we then do: register each address for sign-in, allow it to call the
account service and the chain RPC, test one sign-in on your site, and confirm
in the request. Changing or adding an address later is a new approval.

## 9. More detail

- [Connect to Pentagon](https://blockchainsuperheroes.github.io/pg-identity-docs/connect.html):
  the full sign-in and wallet guide with diagrams.
- [TOPUP-AND-POINTS.md](TOPUP-AND-POINTS.md): showing Points and top-up.
- [SIGN-IN-WITH-PENTAGON.md](SIGN-IN-WITH-PENTAGON.md): the sign-in window on
  its own, for pages that cannot show the pill.
- [PENTAGON-LOGIN-STANDARD.md](PENTAGON-LOGIN-STANDARD.md) and
  [AGENTS.md](AGENTS.md): the standard and notes written for Pentagon's own
  teams. Where they differ from this page, this page applies to partners.
- [LEGACY-API.md](LEGACY-API.md): the older direct login calls. Not for
  websites.

The `pill/` folder is an old copy for reading only. Always load the pill from
`pentagon.games` as shown above.

## License

MIT
