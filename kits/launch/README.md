# keldrin Launch Kit (for launchpads)

Show a keldrin check in your launch preview whenever a token is paired with a tokenized stock. Live demo: **[usekeldrin.co/kits/launch](https://usekeldrin.co/kits/launch)**

No key, no account. Facts with sources, never a trading signal.

## The one check, and when

| Moment | What you do |
|---|---|
| 1. The creator picks a tokenized stock as the pair | Call keldrin's Asset Check on that stock token |
| 2. Launch preview | Show the "checked by keldrin" card |
| 3. Token page, after launch | Show the same card, re-checked on load, linking to the full check |

```
GET https://usekeldrin.co/v1/assets/{ticker-or-contract}/check?client=your-launchpad
```

Tickers work anywhere a contract does (`NVDAc`, `TSLAc`). `client` is optional and tells keldrin which app is calling.

## Show the card (browser)

Copy [`keldrin-card.js`](keldrin-card.js) into your app (one file, no dependencies, MIT) and host it yourself:

```html
<div id="keldrin-check"></div>
<script type="module">
  import { renderKeldrinCard } from "/js/keldrin-card.js";
  renderKeldrinCard(document.getElementById("keldrin-check"), pairToken, { client: "your-launchpad" });
</script>
```

## Or check on your server

```js
const r = await fetch(`https://usekeldrin.co/v1/assets/${encodeURIComponent(pairToken)}/check?client=your-launchpad`);
if (r.status === 404 || r.status === 400) {
  // not a tokenized stock keldrin tracks: no keldrin card
} else if (!r.ok) {
  // keldrin unavailable: show "not checked", never a pass
} else {
  const { data } = await r.json();
  // data.status: all_checks_passed | review_required | insufficient_information | verification_failed
  // data.checks: identity, nav_freshness, market_session, liquidity, corporate_action, ...
}
```

## What to show for each result

| keldrin says | Show |
|---|---|
| `all_checks_passed` | The card, green. Still not a "safe" label. |
| `review_required` | The card, with the lines to review (for example: US market closed, so the official price may not be updating). |
| `insufficient_information` | The card, grey. Never call it verified. |
| `verification_failed` | The card, red. Consider warning the creator before launch. |
| 404 `UNKNOWN_ASSET` or 400 `BAD_ADDRESS` | No card. A token using a stock's name is not the issued token. |
| Timeout or error | "Not checked". Never a pass. |

## What keldrin is not

- Never a trading signal, a "buy" or a "safe to trade" verdict.
- Not a price oracle: don't settle trades or liquidate loans on keldrin's prices.
- Not an endorsement of any token, pair or launch.

More: [docs](https://usekeldrin.co/docs) · [Asset Check](https://usekeldrin.co/docs#asset-check) · [talk to us](https://usekeldrin.co/contact)
