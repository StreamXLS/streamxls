# StreamXLS RTD reference

Complete reference for the RTD vocabulary the StreamXLS engine serves: topics, market-data fields, contract keys, StageOrder write keys, order and position fields, status and metadata fields, account keys, configuration keys, and cell-error semantics. Every RTD formula takes the form `=RTD("tws.rtd", , "{arguments…}")`.

Generated from the engine. The topics, fields, and keys below are taken from the shipping code and re-checked against it by the test suite on every run, so the names here are the names your installed engine answers to. Every name the code yields is either described here, listed as unsupported, or held back by name in the suite — a few developer-only settings and one unpublished field — so nothing drifts out of the reference silently. The descriptions beside the names are written and reviewed by hand.

**Numbers quoted in prose are documentation, not contract.** Ranges, defaults, and limits written into the text — configuration value ranges especially — are maintained by hand and can lag a release. Where a number matters, trust the engine over this page: it validates the value you supply, falls back or clamps when the value is out of range, and reports what it did in the `CONFIGWARNINGS` status field. The prose around the names is written and reviewed by hand; the suite checks the names, not the sentences.

## 1. Topic and category arguments

A category argument as the first non-connection argument selects the request type. Market-data topics carry no category argument — a contract plus a field name routes to market data.

| Argument | Request type |
| --- | --- |
| `ACCOUNT` | Account value for one account, or for the consolidated account when the account is blank or `*` or `All` (e.g. NetLiquidation). |
| `POSITION` | A single position (one contract, one or more accounts). |
| `POSITIONS` | A positions list (SymbolsCsv / ConIdCsv). |
| `ORDER` | A single order addressed by permId. |
| `ORDERS` | An orders list (ListCsv / OpenListCsv). |
| `STATUS` | A connection status field addressed by name — the closed status-field set (including the four `UPDATE_*` update-check fields it shares with metadata). Metadata fields (`VERSION`, `LICENSE_*`, `TWSAPI_*`, …) are addressed by *bare* name, not through this argument. |
| `SENDORDER` | Stage an order in TWS (synonym of StageOrder). |
| `STAGEORDER` | Stage an order in TWS (the canonical name; SENDORDER is an accepted synonym). |

### Resolution order

The request type is resolved by scanning the arguments in this order, first match wins: (1) a bare metadata field name; (2) an explicit category argument from the table above; (3) a bare option-definition field name; (4) a bare name-addressable status field. If none match, the request is treated as market data. `MARKETDATATYPE` is deliberately excluded from the bare-status fall-through so a per-contract `MARKETDATATYPE` stays market data; reach the connection-level status field via the explicit `status` argument.

First match wins, but the arguments it did not match are not ignored. A `status` field answers for the connection as a whole and a metadata field for StreamXLS as a whole — neither takes an account, a contract, or a second field — so once a formula resolves to `status` or to metadata, any other argument that is not a [connection argument](#connection-arguments) returns an error naming the argument it cannot honor instead of answering a different question from the one written. This holds wherever the argument sits, before or after the field. Blank arguments are connection slots, not extra arguments, so a trailing empty cell is always safe. Name one field per cell: `=RTD("tws.rtd", , "ISCONNECTED", "U1234567")`, `=RTD("tws.rtd", , "AAPL", "BID", "ISCONNECTED")` and `=RTD("tws.rtd", , "AAPL", "BID", "status", "ISCONNECTED")` are errors, not an `ISCONNECTED` reading.

## 2. Market-data fields

Request with a contract and a field name, e.g. `=RTD("tws.rtd", , "AAPL", "BID")`. Field names are case-insensitive. The full supported set is enumerated below by group. *Every* formula names the field it wants: a field name outside the set below fails loud rather than serving some other number under your header.

Two arguments are documented as blank-able — they carry a *meaning* when left empty: the `{Accounts}` filter on `position`/`positions`/`orders` (blank = all accounts, same as `*` or `All`), and the connection argument (blank = the default connection — the demo workbook's `A2` "Custom connection" cell). Every *other* argument left blank is simply dropped, provided the formula names its field as above. Write a blank-able connection reference *last*: on `position` and `positions` the first argument slot belongs to the `{Accounts}` filter, so a blank connection cell placed ahead of the contract takes that slot, and a filled accounts cell then lands in the next slot — the contract on `position`, the field on `positions` — and fails loud.

The *first* bare argument is read as the ticker (or contract spec), even when it spells a field name (several field names, e.g. `OPEN` and `LOW`, are also real ticker symbols). Name your field in a later argument; a formula whose only argument is a field name draws the field-is-required error. A bare argument that follows a contract key is not read as the ticker: `"sec=STK","SPY","BID"` returns `No contract specified`. Put the ticker first, or enter it as `sym=SPY`. With the contract supplied entirely by keys (`sym=`/`conid=`/`loc=`), a lone bare argument is read as the field.

The field can also be named explicitly, as its own `qt=BID` argument or as a segment of a combined spec (`sym=SPY;qt=BID`). The vocabulary is the same as the bare form; a `qt=` value outside the set below fails loud rather than falling back to `LAST`, and naming two *different* fields (two disagreeing `qt=` arguments, or `qt=` against a differing bare field name) fails loud rather than guessing which you meant.

### Market data — core price and size

| Field | Description |
| --- | --- |
| `BID` | Best (highest) bid price. |
| `BIDSIZE` | Size available at the best bid. |
| `ASK` | Best (lowest) ask price. |
| `ASKSIZE` | Size available at the best ask. |
| `LAST` | Last traded price. |
| `LASTSIZE` | Size of the last trade. |
| `OPEN` | Today's opening price. |
| `HIGH` | Today's session high. |
| `LOW` | Today's session low. |
| `CLOSE` | Previous session's closing price. |
| `VOLUME` | Cumulative traded volume for the session. |
| `BIDEXCH` | Exchange(s) posting the best bid. |
| `ASKEXCH` | Exchange(s) posting the best ask. |
| `LASTEXCH` | Exchange of the last trade. |
| `LASTTIME` | Timestamp of the last trade: Unix epoch *seconds* as text. Convert to Excel UTC with `=value/86400 + DATE(1970,1,1)`. |
| `HALTED` | Trading-halt indicator (0 = not halted; >0 = halted). |

### Size and volume units

**Sizes and volume for US stocks may arrive in round lots (i.e., units of 100 shares) rather than in shares.** The unit is set in TWS, via two separate checkboxes under *Global Configuration → API → Settings*:

- **"Send market data in lots for US stocks for dual-mode API clients"** — governs `BIDSIZE`, `ASKSIZE`, `LASTSIZE` and their `DELAYED*` twins. IBKR labels this one *(Not recommended)*.
- **"Send volumes in lots from all market data sources for US stocks"** — governs `VOLUME` and `DELAYEDVOLUME`.

Because they are set separately, sizes in shares beside a volume still counted in lots is a perfectly ordinary configuration — check both before trusting either. While a box is checked, its fields arrive divided by 100 and rounded down. Two symptoms to recognize:

- **A `0` size standing beside a live price.** An inside bid of 40 shares truncates to `0` while `BID` keeps quoting: the `0` means "less than one round lot", not "no size" — where a quote is genuinely absent the formula reports `#N/A`. Odd-lot insides are common on higher-priced single stocks and rare on large ETFs, so a block of `0 x 0` sizes under real prices on the former is faithful data, not a dropped subscription.
- **A session that traded 74.3 million shares reporting `742,668`.**

Clearing a checkbox switches its fields to share counts, and those cells then show values 100× larger. The settings name US stocks; other markets follow their own exchange conventions. The `ODDLOT*` fields below are a *separate* quote feed rather than a shares-unit view of the fields above — they report an odd-lot best bid and ask where your subscription supplies one.

### Market data — odd-lot quotes

| Field | Description |
| --- | --- |
| `ODDLOTBID` | Odd-lot best bid price. |
| `ODDLOTASK` | Odd-lot best ask price. |
| `ODDLOTBIDSIZE` | Size at the odd-lot best bid. |
| `ODDLOTASKSIZE` | Size at the odd-lot best ask. |
| `ODDLOTBIDEXCH` | Exchange posting the odd-lot best bid. |
| `ODDLOTASKEXCH` | Exchange posting the odd-lot best ask. |

### Market data — derived prices

| Field | Description |
| --- | --- |
| `MARKETPRICE` | Derived mid: `(BID+ASK)/2` when both present, else `LAST`, else `CLOSE`; `#N/A` until a source is available. Never rolls back, and is not blanked by an outage, on the same rules as `LASTORCLOSE`. |
| `LASTORCLOSE` | LAST when available, otherwise CLOSE. Always shows the most recent price available, including through an outage: unlike every other market-data field, it is not blanked by a connection loss or by error 1100. Never rolls back — once a trade has been shown, the prior session's CLOSE does not replace it — the one exception is IBKR withdrawing the trade, after which the value falls back to CLOSE. The CLOSE fills the cell only when it is blank (nothing has priced it yet), and TWS delivering a settle from a later session displaces a held trade. `LASTORCLOSE` shows the last trade when there is one and the close otherwise, and the cell does not say which of the two it is showing. (To get a value that is only ever a trade, use `LAST`.) |

### Market data — data-tier indicators

| Field | Description |
| --- | --- |
| `MARKETDATATYPE` | Market-data tier TWS is actually serving this contract (1 real-time, 2 frozen, 3 delayed, 4 delayed-frozen); #N/A until reported. |
| `ISDELAYED` | 1 when the served tier is delayed (3 or 4), 0 when real-time/frozen (1 or 2); #N/A until reported. |

### Market data — option computation (greeks)

| Field | Description |
| --- | --- |
| `BIDTICKATTRIB` | Tick attributes for the bid option-computation snapshot. |
| `BIDIMPLIEDVOL` | Implied volatility from the bid option computation. |
| `BIDDELTA` | Option delta from the bid computation. |
| `BIDOPTPRICE` | Option price used in the bid computation. |
| `BIDPVDIVIDEND` | Present value of dividends from the bid computation. |
| `BIDGAMMA` | Option gamma from the bid computation. |
| `BIDVEGA` | Option vega from the bid computation. |
| `BIDTHETA` | Option theta from the bid computation. |
| `BIDUNDPRICE` | Underlying price used in the bid computation. |
| `ASKTICKATTRIB` | Tick attributes for the ask option-computation snapshot. |
| `ASKIMPLIEDVOL` | Implied volatility from the ask option computation. |
| `ASKDELTA` | Option delta from the ask computation. |
| `ASKOPTPRICE` | Option price used in the ask computation. |
| `ASKPVDIVIDEND` | Present value of dividends from the ask computation. |
| `ASKGAMMA` | Option gamma from the ask computation. |
| `ASKVEGA` | Option vega from the ask computation. |
| `ASKTHETA` | Option theta from the ask computation. |
| `ASKUNDPRICE` | Underlying price used in the ask computation. |
| `LASTTICKATTRIB` | Tick attributes for the last option-computation snapshot. |
| `LASTIMPLIEDVOL` | Implied volatility from the last option computation. |
| `LASTDELTA` | Option delta from the last computation. |
| `LASTOPTPRICE` | Option price used in the last computation. |
| `LASTPVDIVIDEND` | Present value of dividends from the last computation. |
| `LASTGAMMA` | Option gamma from the last computation. |
| `LASTVEGA` | Option vega from the last computation. |
| `LASTTHETA` | Option theta from the last computation. |
| `LASTUNDPRICE` | Underlying price used in the last computation. |
| `MODELTICKATTRIB` | Tick attributes for the model option-computation snapshot. |
| `MODELIMPLIEDVOL` | Implied volatility from the model option computation. |
| `MODELDELTA` | Option delta from the model computation. |
| `MODELOPTPRICE` | Option price used in the model computation. |
| `MODELPVDIVIDEND` | Present value of dividends from the model computation. |
| `MODELGAMMA` | Option gamma from the model computation. |
| `MODELVEGA` | Option vega from the model computation. |
| `MODELTHETA` | Option theta from the model computation. |
| `MODELUNDPRICE` | Underlying price used in the model computation. |

### Market data — generic ticks

| Field | Description |
| --- | --- |
| `AUCTIONVOLUME` | Auction volume. |
| `AUCTIONIMBALANCE` | Auction imbalance. |
| `AUCTIONPRICE` | Auction (indicative) price. |
| `REGULATORYIMBALANCE` | Regulatory imbalance. |
| `PLPRICE` | Current P&L mark price. |
| `CREDITMANMARKPRICE` | CreditMan mark price. |
| `CREDITMANSLOWMARKPRICE` | CreditMan slow mark price. |
| `CALLOPTIONVOLUME` | Call option volume. |
| `PUTOPTIONVOLUME` | Put option volume. |
| `CALLOPTIONOPENINTEREST` | Call option open interest. |
| `PUTOPTIONOPENINTEREST` | Put option open interest. |
| `OPTIONHISTORICALVOL` | 30-day historical volatility of the underlying (IB generic tick 104; stocks). |
| `RTHISTORICALVOL` | 30-day real-time historical volatility (IB generic tick 411; futures only). |
| `OPTIONIMPLIEDVOL` | IB's 30-day at-market implied-volatility estimate for the underlying, computed from option prices in two consecutive expirations (IB generic tick 106). |
| `INDEXFUTUREPREMIUM` | Index future premium (indices only). |
| `SHORTABLE` | Shortability indicator (higher = easier to borrow). |
| `SHORTABLESHARES` | Number of shortable shares available. |
| `ESTIMATEDIPOMIDPOINT` | Estimated IPO midpoint price. |
| `FINALIPOLAST` | Final IPO opening/last price. |
| `TRADECOUNT` | Trade count for the session. |
| `TRADERATE` | Trades per minute. |
| `VOLUMERATE` | Volume per minute. |
| `LASTRTHTRADE` | Last regular-trading-hours trade price. |
| `IBDIVIDENDS` | IBKR dividend estimates. |
| `BONDMULTIPLIER` | Bond multiplier. |
| `AVGVOLUME` | Average daily volume. |
| `WEEK13HI` | 13-week high. |
| `WEEK13LO` | 13-week low. |
| `WEEK26HI` | 26-week high. |
| `WEEK26LO` | 26-week low. |
| `WEEK52HI` | 52-week high. |
| `WEEK52LO` | 52-week low. |
| `SHORTTERMVOLUME3MIN` | 3-minute short-term volume. |
| `SHORTTERMVOLUME5MIN` | 5-minute short-term volume. |
| `SHORTTERMVOLUME10MIN` | 10-minute short-term volume. |
| `FUTURESOPENINTEREST` | Futures open interest. |
| `AVGOPTVOLUME` | Average option volume. |
| `ETFNAVLAST` | ETF net asset value, last (only when TWS has a value for the fund). |

`ETFNAVLAST` returns a value only when TWS itself has a NAV for the fund; otherwise TWS sends nothing and no error, so the formula returns `#N/A` until a value arrives. That is the fail-loud rule working as intended: the formula reports that it has no value rather than returning a blank or a stale one. (The demo workbooks wrap their market-data formulas in `IFERROR`, so their cells show a blank instead.) To check, look at the fund in TWS itself: if TWS shows no NAV for it, StreamXLS cannot show any either. (The converse does not follow: TWS's own display can draw on data paths the API does not expose, so NAV visible in TWS does not guarantee the API delivers it.) After the close, `ETFNAVLAST` returns the last NAV value TWS has for the fund, which is not necessarily the fund's official end-of-day NAV. `ETFNAVHIGH`, `ETFNAVLOW` and `ETFFROZENNAVLAST` are not available: TWS no longer sends them, so a formula that names any of them returns `RTD error: Unknown field 'ETFNAVHIGH'. See streamxls.com/docs-reference for supported fields.` (with the name the formula uses).

### Market data — delayed fields

| Field | Description |
| --- | --- |
| `DELAYEDBID` | Delayed best bid price. |
| `DELAYEDASK` | Delayed best ask price. |
| `DELAYEDLAST` | Delayed last trade price. |
| `DELAYEDBIDSIZE` | Delayed best-bid size. |
| `DELAYEDASKSIZE` | Delayed best-ask size. |
| `DELAYEDLASTSIZE` | Delayed last-trade size. |
| `DELAYEDHIGH` | Delayed session high. |
| `DELAYEDLOW` | Delayed session low. |
| `DELAYEDVOLUME` | Delayed cumulative volume. |
| `DELAYEDCLOSE` | Delayed previous close. |
| `DELAYEDOPEN` | Delayed session open. |
| `DELAYEDLASTTIMESTAMP` | Delayed last-trade timestamp, in the same Unix epoch seconds as `LASTTIME`. |
| `DELAYEDHALTED` | Delayed halt indicator. |

### Disconnect behavior (the #N/A class)

On a TWS disconnect, market-data cells follow one of five rules, keyed off the *configured* market-data tier (`TWS_RTD_MARKET_DATA_TYPE`), not the per-request served tier. The principle behind the split: a cell keeps its last value only when that value is a fact about something that has already happened. A value whose only honest reading is *as of now* has no honest reading while the connection is down, so it fails loud instead.

- Quote family → #N/A in every tier. A standing bid/ask dies with the session that carried it, so every quote cell fails loud on disconnect regardless of tier: `ASK`, `ASKEXCH`, `ASKSIZE`, `BID`, `BIDEXCH`, `BIDSIZE`, `DELAYEDASK`, `DELAYEDASKSIZE`, `DELAYEDBID`, `DELAYEDBIDSIZE`, `ODDLOTASK`, `ODDLOTASKEXCH`, `ODDLOTASKSIZE`, `ODDLOTBID`, `ODDLOTBIDEXCH`, `ODDLOTBIDSIZE`.
- Live standing state → #N/A in every tier. A halt flag, a shortability, an auction's indicative price or imbalance, a trailing-window rate or short-term volume, a live mark, an indicative IPO midpoint, a live ETF NAV, an index-future premium, an implied-volatility estimate for the underlying — each of these describes the market *right now*, and nobody has observed it since the connection dropped. A `HALTED` of 0 would assert that the contract is trading normally on no information at all, so instead these cells fail loud until the data returns: `AUCTIONIMBALANCE`, `AUCTIONPRICE`, `AUCTIONVOLUME`, `CREDITMANMARKPRICE`, `CREDITMANSLOWMARKPRICE`, `DELAYEDHALTED`, `ESTIMATEDIPOMIDPOINT`, `ETFNAVLAST`, `HALTED`, `INDEXFUTUREPREMIUM`, `OPTIONIMPLIEDVOL`, `PLPRICE`, `REGULATORYIMBALANCE`, `SHORTABLE`, `SHORTABLESHARES`, `SHORTTERMVOLUME10MIN`, `SHORTTERMVOLUME3MIN`, `SHORTTERMVOLUME5MIN`, `TRADERATE`, `VOLUMERATE`. For some contracts TWS does not resend one of these fields after a reconnect, and the cell can then stay `#N/A` for the rest of the session rather than clearing when the rest of the sheet resumes.
- Option computations → #N/A in every tier. All four groups — `BID`, `ASK`, `LAST` and `MODEL`, each with implied volatility, delta, gamma, vega, theta, the option price, the PV of dividends, the underlying price and the tick attributes — are computed from a book that belongs to the session that has just ended. `BIDUNDPRICE` is the underlying price used in the bid computation and `BIDOPTPRICE` the option price implied by that same bid; `MODELUNDPRICE` is likewise an underlying price nobody has observed since the connection dropped. Keeping any of them would leave a price on screen that nothing current supports. This holds in every tier, including the frozen tiers where `LAST` itself keeps its last value: opting into a stale last PRICE is not opting into greeks computed off it. `OPTIONHISTORICALVOL` and `RTHISTORICALVOL` are 30-day realized-volatility statistics over elapsed history and keep their last value; `OPTIONIMPLIEDVOL` — IB's 30-day at-market implied-volatility estimate for the underlying, computed from current option prices — shows `#N/A` with the rest of the live standing state.
- `LAST` / `DELAYEDLAST` → tier-dependent. Under the real-time (1) and delayed (3) tiers a stale last shows `#N/A` unless `TWS_RTD_PRESERVE_ON_DISCONNECT` is on; under the frozen (2) and delayed-frozen (4) tiers it keeps its last-seen value.
- Everything else → keep-last, and each group keeps its value for a reason you can check: a fact about a **completed event** (the last trade's attributes LASTSIZE / LASTEXCH / LASTTIME, LASTRTHTRADE, FINALIPOLAST); a fact about **this session** (OPEN / HIGH / LOW / CLOSE / VOLUME, the trade and option-volume counts — a session's facts do not change because the connection dropped); a statistic over **elapsed history** (the 13/26/52-week ranges, the average volumes) or a settled daily figure (open interest); the two historical volatilities (statistics over elapsed history); **contract reference data** (BONDMULTIPLIER, IBDIVIDENDS); and the two derived prices MARKETPRICE / LASTORCLOSE, which exist to always show the most recent price available.

A TWS data-connectivity loss (error 1100) is stronger still: every market-data cell goes `#N/A`, keep-last families included, until connectivity returns. While TWS reconnects to IBKR it usually sends each real-time contract's current `HIGH`, `LOW` and last trade again, and often its `VOLUME`; after a 1102 ("data maintained") StreamXLS shows those values. For some contracts TWS does not resend every field after the outage — a field that seldom or never changes, such as `HIGH`, `LOW` or a currency pair's `VOLUME`, and on some lines the `BID` and `ASK` while trades resume — and the formula can then return `#N/A` until TWS next sends it, which may not happen that session. To refill such a formula, press `Ctrl+Alt+F` in TWS (Simulate Market Data Disconnect: TWS reconnects to its data farms and resends the quotes within seconds; a `VOLUME` may still wait for the next trade), or restart TWS (**File → Restart**). The two derived prices are the deliberate exception — `MARKETPRICE` and `LASTORCLOSE` exist to always show the most recent price available, so they hold their value through a 1100 exactly as they do through a socket disconnect.

### When TWS withdraws a value

TWS answers "there is no value for this field right now" with a documented no-data marker instead of a number — most visibly at a session reset, when yesterday's high or open is no longer the answer and today's does not exist yet, and at the close, where the quote fields withdraw as a price/size pair. StreamXLS shows that answer as `#N/A`. The cell that was showing a number goes `#N/A` rather than keeping it: TWS is the source of truth, and a session high that does not yet exist must not show yesterday's. TWS does not always send that marker: after TWS's nightly reset, a formula already returning a stock's or ETF's `HIGH`, `LOW` or `OPEN` can keep returning the previous session's value until TWS sends a new one, while the same formula entered after the reset returns `#N/A`.

This is not a price-fields-only rule. The same marker on a non-price field — an implied or historical volatility, a shortability or halt indicator, a trade or volume rate, a count — is read the same way and shows `#N/A`, never the marker itself as a number. The exceptions are the three fields whose value is genuinely signed, where a negative reading is data rather than an answer of "none": `INDEXFUTUREPREMIUM`, `AUCTIONIMBALANCE` and `REGULATORYIMBALANCE`. A zero on these fields is a reading, not a withdrawal — `HALTED` of 0 means not halted, and a count of 0 means none yet — with one caveat that still stands: on the newer binary message format TWS may choose to send, a field delivered with no value at all arrives as a 0, and StreamXLS cannot at present tell it from a real zero.

Three consequences worth knowing. A field showing nothing yet is left alone — a withdrawal of nothing is not news, and a cell showing its delayed feed keeps showing it. The next genuine value repaints the cell normally; a withdrawal is not a latch. And a withdrawn input takes `MARKETPRICE` / `LASTORCLOSE` with it whenever the withdrawn field is the one that produced the number showing there — they do not go on quoting a price TWS has retracted. If another input can still answer (a trade, a quote, the previous close), the cell refills from that input in the same update rather than staying `#N/A`.

## 3. Contract specification keys

Contracts can be given as a simple ticker (`AAPL`), a slash form (`AAPL@SMART/STK/USD`), a pipe form (`SPY|OPT|20251219|C|450`), an FX pair (`EUR.USD/CASH`), or explicit `key=value` arguments. The canonical keys and their accepted aliases are below (case-insensitive). Worked examples of the common forms are in [manual.md](manual.md).

**One key per argument, or every key in one argument.** The keys below can be written as separate RTD arguments (`"sym=SPY", "sec=OPT", …`) or joined into a *single* argument with semicolons (`"sym=SPY;sec=OPT;strike=680;right=C;exp=20261218"`); market-data, option-definition and `StageOrder` formulas parse the two identically, and a `StageOrder` argument may mix contract and order keys freely. The `position` topic accepts *only* the joined form — it reads one argument as the contract and the next as the field, so a second `key=value` argument fails loud as an unsupported position field. Some `StageOrder` keys must be written as their *own* argument, for two different reasons: `tag`, `account`, `fagroup`, `ocagroup` (and `tag`'s synonyms) are free text, so each keeps everything after its `=` and a `;` there is *data*, not a separator; `algoparams` is judged *whole* by its own grammar, which rejects a `;` outright ([section 4](#4-stageorder-write-keys)). Written joined — *behind* another key, or with a recognized key inside its own value (`"tag=ORD17;exch=CBOT"`) — the argument fails loud rather than guessing where the value ends. A *connection* argument (`paper`, `gw`, `gwpaper`, `host=`, `port=`, `clientid=`, `host:port`) must stand alone for a different reason again: it is read from the *whole* argument, so joined with a `;` it would be invisible to the connection and the order would stage on the default TWS — it fails loud instead.

| Canonical key | Aliases | Description |
| --- | --- | --- |
| `symbol` | `sym` | Underlying symbol. |
| `sectype` | `sec`, `securitytype` | Security type (`STK`, `OPT`, `FUT`, `FOP`, `CASH`, `IND`, …). |
| `exchange` | `exch` | Routing exchange (`SMART` for the universal router). |
| `primaryexch` | `prim`, `primary`, `primaryexchange`, `primexch` | Primary listing exchange (disambiguates `SMART`-routed symbols). |
| `currency` | `cur`, `curr` | Trading currency. |
| `expiry` | `exp`, `expiration`, `lasttradedate` | Expiration date (YYYYMM or YYYYMMDD) for options/futures. A `position` filter on a future matches only the exact YYYYMMDD last-trade date TWS reports for the held contract — the YYYYMM contract-month form accepted for market data and `StageOrder` never matches a position; use YYYYMMDD (or `conid=`) there. |
| `strike` | `strikeprice` | Option strike price. |
| `right` | `optiontype`, `putcall` | Option right: `C` (call) or `P` (put). |
| `multiplier` | `mult` | Contract multiplier. `mult=` is a plain number: a period for the decimal, no thousands separator (`0.01`, `1000`); a comma is refused, in every region. |
| `localsymbol` | `loc`, `local` | Exchange-specific local symbol. |
| `tradingclass` | `class`, `tc` | Trading class. It identifies a contract; on the option-definition fields of [section 8](#8-position-list-and-option-definition-fields) it does not filter the chain. |
| `conid` | `contractid` | TWS contract ID (authoritative when present). |

Defaults when a symbol-only request omits them, for market-data and option-definition contract parsing: security type `STK`, exchange `SMART`, currency `USD`. A position-topic contract defaults the same security type and currency but deliberately leaves the exchange *unconstrained* (blank), so a symbol-only spec matches the position on whatever exchange TWS reports rather than being pinned to `SMART`. When a `conid` is supplied the security type and currency are left to TWS; the exchange still defaults to `SMART` unless the spec supplies `exch` or a `localsymbol`. A position spec that names `SMART` with a primary exchange (`AAPL@SMART/NASDAQ/STK/USD`) matches the holding on that primary exchange. If TWS refuses a `conid=` market-data request at `SMART`, StreamXLS looks the ConID up once and requests it on the exchange TWS names.

**Case, and one contract per formula.** Values are upper-cased for you on every notation — `sym=spy`, `SPY|opt|…` and `spy@smart/stk` ask for the same contracts as their upper-case spellings, and two case spellings of one contract therefore share one subscription. The two exceptions are `localsymbol` and `tradingclass`, which are case-significant on TWS and are passed through exactly as typed. A `key=value` argument beats a compact-form segment for the same field, so a column can override one part without rewriting the spec string — *except* the symbol: a ticker shorthand that contradicts `sym=`, or that stands beside a `conid=`, names a second instrument rather than overriding an attribute, and fails loud. The pipe form reads exactly five segments (`SYMBOL|SECTYPE|EXPIRY|RIGHT|STRIKE`); a sixth fails loud rather than being dropped — give an exchange or currency as its own `exch=`/`cur=` argument. In the slash form the security type is positional — the first segment after the exchange, or after the primary exchange if you give one — and must be one of TWS's security types (`STK`, `OPT`, `FUT`, `FOP`, `CASH`, `IND`, `BOND`, `CFD`, `CRYPTO`, `WAR`, `IOPT`, `FUND`, `CMDTY`, `BAG`, `BILL`, `CONTFUT`, `FWD`, `FIXED`, `SLB`, `NEWS`, `BSK`, `ICU`, `ICS`); anything else in that slot fails loud, so `AAPL@SMART/NASDAQ` (a primary exchange with no type after it) is refused rather than sent to TWS as `SecType=NASDAQ`. `sec=` is not checked against the list.

**Every key you write must carry a value.** A key with nothing after the `=` — the shape `"cur="&B2` produces when `B2` is blank — fails loud rather than falling back to the default above or discarding a value the ticker shorthand supplied. The same applies to an empty segment of the compact form (`"BHP@ASX/STK/"&B2`, `"BHP@"&B2`, `"EUR."&B2&"/CASH"`) and to the four extension arguments below. *Omitting* a key is always legal; writing it and leaving it empty is not, because an omitted key and an empty one describe different instruments and StreamXLS will not guess which was meant. Build optional arguments with `IF` so they collapse to nothing when the cell is blank (`IF(B2="","","cur="&B2)`) — that idiom leaves a *blank* argument behind, which is dropped so long as the formula names its field ([section 2](#2-market-data-fields)). Two exceptions: the *pipe* form's segments are positional, so an empty segment is how that notation spells "omitted" (`SPY||||` is the plain stock) — its symbol position is required, and so is its *security-type* position whenever a *later* segment is filled in, because an empty security type is read as `STK` and `ES||202612` would otherwise ask for a *stock* carrying a futures expiry; and `StageOrder`'s *order* keys ([section 4](#4-stageorder-write-keys)) keep reading a blank as "not supplied", while its *contract* keys, `exch=` included, follow the rule — except `sym=`/`symbol=`, which are read on that order-key path, so a blank one reads as "not supplied" there: with no `conid=` the order then fails loud for a missing symbol, and with one the `conid` is authoritative anyway. The failure arrives as error text in the cell rather than an Excel error value, so `IFERROR`/`IFNA` will not hide it.

**CFDs.** A market-data formula for a stock or forex CFD (`sec=CFD`) returns `RTD error: Re-route market data request to conId:… exchange:…` (or `#N/A` with **Error display** set to `NA`) and keeps it: TWS serves a CFD's market data on its underlying, and StreamXLS does not follow the re-route.

### Combo and extension arguments

Four further arguments extend a *market-data* request beyond the contract keys above. Each is written `key=value` like the rest and carries its own punctuation inside the value, and each must carry a value (above). `cmb=` is a *list*, so every leg position written must carry a leg: a stray or doubled `;` from a blank cell fails loud rather than quoting a spread with a leg missing, and each leg's four fields (`conId#ratio#action#exchange`) must each carry a value — a blank venue cell fails loud rather than shipping a leg with no exchange, since the leg's venue is part of which price the combo reflects. `StageOrder` accepts none of these arguments — an unrecognized key there fails loud ([section 4](#4-stageorder-write-keys)).

| Argument | Description |
| --- | --- |
| `cmb=` | Legs of a combo (multi-leg) contract, for a `sec=BAG` request: one `conId#ratio#action#exchange` leg per leg, semicolon-separated between legs. Leg actions are `BUY`/`B`, `SELL`/`S`, or `SSHORT`/`SS`, case-insensitive; an unrecognized action fails loud instead of assuming a side. The argument is passed through whole — it is never split on its own semicolons. `combo=` is an accepted spelling. Combos are quotable, not stageable ([section 4](#4-stageorder-write-keys)). |
| `und=` | Delta-neutral hedge contract for a combo request: `conId#delta#price`. All three parts are required, and a malformed one fails loud. |
| `opt=` | TWS request options, passed through verbatim with the market-data request as `tag#value` pairs, semicolon-separated between pairs; a pair that is not `tag#value`, or a tag given twice, returns an error. Omit this argument unless you have been given a specific option to send. |
| `genticks=` | Explicit TWS generic-tick list for the request, comma-separated tick IDs. When it is omitted, StreamXLS sends a default list chosen by security type — the list that carries the generic-tick fields of [section 2](#2-market-data-fields). When it is supplied, it *replaces* that default, so any generic-tick field whose tick is left out stops updating. |

## 4. StageOrder write keys

`=RTD("tws.rtd", , "StageOrder", "sym=AAPL", "side=BUY", "shares=100", "type=LMT", "limit=150")` stages an order in TWS. Every key is `key=value`. An unrecognized `key=value` argument fails loud (a dropped key could stage an order you did not describe); an argument that contains no `=` — anything other than a connection argument — fails loud too, before or after the StageOrder argument, rather than being silently dropped, so write every argument as `key=value`. Keys may be written one per argument or semicolon-joined into a single argument ([section 3](#3-contract-specification-keys)), mixing contract and order keys freely; the rows marked below, and any connection argument, are the exceptions and must each be written as their own argument. The recognized keys, grouped by the logical field they set:

| Keys | Description |
| --- | --- |
| `symbol`, `sym` | Underlying symbol (required). |
| `action`, `side` | BUY or SELL (required). |
| `quantity`, `shares`, `qty`, `size` | Order quantity, integer > 0 (required). |
| `type` | Order type, required; passed to TWS uppercased (e.g. LMT, MKT, STP, STP LMT, TRAIL, TRAIL LIMIT). Internal whitespace is collapsed, so a doubled space between STP and LMT (a concatenation artifact) is read and sent as `STP LMT` instead of slipping past the type-dependent rules. Common alternate spellings (e.g. LIMIT, STOP LIMIT, STPLMT, MARKET ON CLOSE) are read as the type they name: its rules apply, and TWS receives the standard spelling. Not an engine whitelist: LMT/STP LMT require limit and the stop/trailing keys constrain the stop family, but an unlisted type is TWS's to accept or reject. |
| `limit` | Limit price. Required for LMT and STP LMT, and on every type it must be a finite number greater than zero. Rejected loud on the types that cannot carry one (MKT, STP, TRAIL, MOC, MIT, MTL, MKT PRT, BOX TOP), where a limit has no meaning. |
| `stop`, `aux`, `stopprice` | Stop / auxiliary trigger price (STP, STP LMT, TRAIL, TRAIL LIMIT). |
| `trailingpercent` | Trailing percent (TRAIL, TRAIL LIMIT). |
| `trailstop`, `trailstopprice` | Initial trailing *trigger* price, decimal > 0 (TRAIL, TRAIL LIMIT). *Required* for TRAIL LIMIT — TWS rejects a TRAIL LIMIT that has none, answering "Please enter a stop price". Optional for TRAIL, which TWS accepts without one. |
| `limitoffset`, `lmtoffset` | Distance from the trailing trigger to the limit price, any finite decimal (TRAIL LIMIT only; zero and negative offsets are accepted and passed through — their meaning is defined by TWS). Mutually exclusive with `limit`: TRAIL LIMIT requires *exactly one* of the two, and supplying both is rejected by TWS itself ("You must specify one value: limit price or limit price offset value"). Use `limit=` when you want the limit at an exact price. |
| `exchange`, `exch` | Routing exchange (defaults to SMART; required for FUT, FOP, and CASH). |
| `account` | IBKR account to stage into. Advisor (FA) logins need `account` or `fagroup`; without one TWS refuses a default staging (`Error 436`); a `park=true` ticket stages and fails only when you click **Transmit**. A blank `account=` is read as not supplied, as if the argument were left out. [Cannot be joined with `;`](#3-contract-specification-keys). |
| `fagroup` | Financial-advisor allocation group: the group name exactly as TWS shows it, letter case included — a wrong case is rejected by TWS (`Error 201` with its reason), and the cell shows that reason. Advisor (FA) logins need `account` or `fagroup`; without one TWS refuses a default staging (`Error 436`); a `park=true` ticket stages and fails only when you click **Transmit**. [Cannot be joined with `;`](#3-contract-specification-keys). |
| `algostrategy`, `algo` | Algo strategy name. |
| `algoparams` | Algo parameters as pipe-delimited tag=value pairs. Requires `algo=`: the parameters attach to the algo strategy, so without one the whole list would be dropped at staging. The pipe is the only separator — a `,` or `;` inside the value, a segment with no `=`, an empty value, or a repeated tag each fail loud rather than shipping a truncated or corrupted parameter. [Cannot be joined with `;`](#3-contract-specification-keys). |
| `tif` | Time in force (see grammars). |
| `outsiderth` | Allow fills outside regular trading hours (boolean). TWS decides whether outside-RTH applies to an order type and destination. If TWS answers that it ignored the attribute (warning 2109), StreamXLS logs the warning and does not show it in the cell. |
| `goodtilldate`, `gtd` | Good-till date/time (required with tif=GTD). |
| `goodaftertime`, `gat` | Good-after date/time. |
| `hidden` | Hidden order flag (boolean). |
| `display`, `displaysize` | Iceberg display size (integer > 0). |
| `allornone`, `aon` | All-or-none flag (boolean). |
| `minqty` | Minimum fill quantity (integer > 0). |
| `ocagroup` | One-cancels-all group name (with ocatype). [Cannot be joined with `;`](#3-contract-specification-keys). |
| `ocatype` | One-cancels-all type (with ocagroup; see grammars). |
| `park`, `parked`, `saved` | park=true stages a local ticket visible only in the parking user's own TWS (Transmit button) instead of the default deactivated order (Submit button), which is visible to all TWS sessions and survives a TWS restart. |
| `tag`, `nonce`, `seq`, `submit`, `clienttag` | User order tag (composed into OrderRef; see composition). [Cannot be joined with `;`](#3-contract-specification-keys). |

### Synonym groups

Within each group the keys are synonyms — supply at most one; supplying two of the same group fails loud rather than silently dropping a value. Supplying the *same* key twice also fails loud, so `side=BUY`,`side=SELL` is rejected rather than silently staging the later value.

- `symbol` = `sym`
- `action` = `side`
- `quantity` = `shares` = `qty` = `size`
- `exchange` = `exch`
- `algostrategy` = `algo`
- `tag` = `nonce` = `seq` = `submit` = `clienttag`
- `park` = `parked` = `saved`
- `stop` = `aux` = `stopprice`
- `trailstop` = `trailstopprice`
- `limitoffset` = `lmtoffset`
- `goodtilldate` = `gtd`
- `goodaftertime` = `gat`
- `display` = `displaysize`
- `allornone` = `aon`

### Value grammars

- Booleans (`park`, `outsiderth`, `hidden`, `allornone`): `TRUE`/`1`/`YES` or `FALSE`/`0`/`NO`; anything else fails loud.
- Time-in-force (`tif`): one of `DAY`, `GTC`, `IOC`, `FOK`, `OPG`, `GTD`. `GTD` requires `goodtilldate`, and `goodtilldate` requires `tif=GTD`.
- OCA type (`ocatype`): `1`, `2`, `3` (1 = cancel remaining with block, 2 = reduce remaining with block, 3 = reduce remaining without block); `ocagroup` and `ocatype` are required together.
- Date/time (`goodtilldate`, `goodaftertime`): `YYYYMMDD [HH:MM:SS [TZ]]`, validated as a real calendar date/time.
- Prices (`limit`, `stop`): `limit`, when supplied, must be a finite decimal `> 0` *whatever* the order type, and `LMT` / `STP LMT` *require* it; it is refused on the types that cannot carry one (`MKT`, `STP`, `TRAIL`, `MOC`, `MIT`, `MTL`, `MKT PRT`, `BOX TOP`), where a limit has no meaning. `stop` (aliases `aux` / `stopprice`), when supplied, must be a finite decimal `> 0`. `STP` and `STP LMT` *require* `stop`; `stop` is accepted only for `STP`, `STP LMT`, `TRAIL`, `TRAIL LIMIT`.
- Trailing (`trailingpercent`): when supplied, a finite decimal in `(0, 100]`; accepted only for `TRAIL` / `TRAIL LIMIT`. `TRAIL` and `TRAIL LIMIT` each require *exactly one* of `stop` (the trailing amount) or `trailingpercent`.
- Trailing trigger and limit offset (`trailstop`, `limitoffset`): `trailstop` (alias `trailstopprice`) is a finite decimal `> 0` and is accepted only for `TRAIL` / `TRAIL LIMIT`; `limitoffset` (alias `lmtoffset`) is any finite decimal (zero and negative offsets are accepted by TWS and pass through verbatim) and is accepted only for `TRAIL LIMIT`. `TRAIL LIMIT` *requires* `trailstop` and *exactly one* of `limit` or `limitoffset` — TWS rejects the order outright without a trigger price, and rejects a limit price and a limit offset supplied together.

### Contract keys

StageOrder accepts the full single-leg contract vocabulary: the contract keys of [section 3](#3-contract-specification-keys) (`sec`, `cur`, `exp`, `strike`, `right`, `mult`, `loc`, `tc`, `prim`) plus `conid`, resolved through the same contract-key aliases documented there. When omitted, security type defaults to `STK` and currency to `USD`. Every order/contract key must appear *after* the `StageOrder` argument (anything placed before it other than a connection argument fails loud), and a contract key supplied with an empty value fails loud rather than silently defaulting.

- `conid`: integer > 0. Identifies the contract by itself — supplying `sym` or any other contract descriptor alongside it fails loud; only `exchange` may accompany `conid`.
- `sec`: one of `STK`, `OPT`, `FUT`, `FOP`, `CASH`, `IND`, `CFD`, `BOND`, `FUND`, `CMDTY`, `WAR`. `BAG` (combo) is rejected. `OPT`/`FOP` require `exp`, `strike`, and `right` (or a `loc` that resolves them), and so does `WAR` (a warrant is named the same way an option is — IBKR's own warrant contract carries an expiry, a strike and a right); `FUT` requires `exp` (or `loc`); `exp` is accepted for `OPT`/`FOP`/`FUT`/`WAR`; `strike` and `right` for `OPT`/`FOP`/`WAR` only. `BOND` must be named by a security identifier: write the CUSIP or ISIN as `sym` (this is how IBKR identifies a bond), or supply `loc`, or `conid` alone. An issuer's ticker in `sym` matches every bond that issuer has outstanding and is rejected, so an order can never be staged against a bond TWS picked rather than the one you named. One caveat on `WAR`: the expiry/strike/right quad narrows a warrant but does not always single one out — several issuers can list warrants with the same terms on the same venue — so use `loc` or `conid` when you need certainty about *which* warrant.
- `cur`: 3-letter currency code.
- `exp`: `YYYYMM` or `YYYYMMDD`, validated as a real calendar date.
- `strike`: decimal > 0 (invariant parse — a comma decimal fails loud).
- `right`: `C`/`CALL` or `P`/`PUT` (normalized to `C`/`P`).
- `mult`: decimal > 0 (fractional ratios are ordinary on warrants).
- `loc` / `tc`: free text, preserved verbatim (case- and space-significant on TWS).
- `prim`: primary listing exchange (upper-cased).

### Capability boundary

StageOrder stages single-leg orders across the full contract vocabulary above, defaulting to `STK`/`USD` only when `sec`/`cur` are omitted. Combo (multi-leg / `sec=BAG`) staging is *not* supported. There is no cancel or replace verb from a formula: a staged order sits in TWS deactivated (or, under `park=true`, with transmit suppressed) and reaches the market only when a human transmits it there; all subsequent modification, cancellation, and transmission happen in TWS. The engine re-checks this at the socket boundary before every StageOrder reaches TWS — the order must be either transmit-suppressed, or deactivated on a connection whose negotiated ServerVersion (216 or newer) carries the deactivated flag, and the send is refused otherwise; the test suite pins that check. By default the order is staged deactivated (visible in TWS order lists, survives a TWS restart); `park=true` stages it instead as a local order-entry ticket, visible only in the parking user's own TWS.

### Order reference composition

The `tag` key (aliases `nonce`, `seq`, `submit`, `clienttag`) is preserved verbatim and tail-composed with an engine identity token into the order's OrderRef as `{tag}|SXLS:{token}` (bare `SXLS:{token}` when no tag). The engine token at the tail is how a whole-day order replay is matched back to the exact cell that staged it; the composed reference is capped at 64 characters and an over-length order fails loud before staging.

## 5. Order read fields

`=RTD("tws.rtd", , "order", "{permId}", "{field}")` reads one field of one order (addressed by permId; the field is named, never inferred). The vocabulary is a closed set — an unknown field fails loud. Canonical fields:

| Field | Aliases | Description |
| --- | --- | --- |
| `STATUS` | — | Current order status (see [section 7](#7-order-status-vocabulary)). |
| `FILLED` | — | Filled quantity. #N/A until TWS has reported the order's fill count. |
| `REMAINING` | — | Remaining (unfilled) quantity. `#N/A` until TWS has reported the order's remaining quantity, and for a partly filled, canceled order that StreamXLS first meets in TWS's completed orders after TWS has re-loaded that order's details from IBKR — after TWS restarts, after IBKR's nightly reset, or for an order placed outside this TWS — because TWS's re-loaded record then holds either the unfilled quantity or its full order size, and nothing in it says which. When that quantity is smaller than the filled quantity it can only be the unfilled quantity, and shows. Otherwise the `#N/A` stays. It arises in a workbook opened after TWS restarted, or after IBKR's nightly reset, that day, and for orders placed in another TWS or IBKR app. Also `#N/A` when that record contradicts the order size StreamXLS holds. Check the order in TWS. |
| `AVGFILLPRICE` | — | Average fill price. Populated from TWS's live order status, and — for orders whose average the status stream never delivered, such as orders already complete when StreamXLS connected or orders placed and filled in TWS without ever appearing open to StreamXLS — from the day's execution reports, read when such an order is first reported complete. 0 for an order with no fills once TWS has reported its fill count. It shows an average only while that average covers every filled share. #N/A before TWS has reported the order's fill count; for a working order with fills whose average for that fill count TWS's order status has not yet sent; for an order that was working when the connection was lost, until TWS re-delivers its fill count (and, for an order with fills, its average); for a combo (BAG) order with fills, whose execution reports are per leg; and for an order whose reported fills do not cover its filled quantity: #N/A is shown rather than an average that might not cover every fill. An order that filled across more than one day is covered — TWS's execution reports carry the order's running total and running average, so the report that completes it covers every fill. |
| `WHYHELD` | — | Reason the order is held, if any; #N/A while TWS reports none. The TWS API documents one value — `locate`, for a short sale held while TWS locates shares. TWS 10.52 sends it; TWS 10.50 sent the field empty even while TWS itself displayed the locate pending indicator. |
| `WARNINGTEXT` | — | TWS warning text for the order; #N/A while TWS reports none. |
| `PERMID` | — | Permanent order ID (stable across sessions). |
| `ORDERID` | — | Client order ID. |
| `PARENTID` | — | Parent order ID (bracket/child orders). |
| `CLIENTID` | — | API client ID the order originated from. |
| `ACCOUNT` | — | IBKR account number. #N/A when the order was submitted to an advisor group rather than one account (e.g. TWS's `All` group): TWS sends no account field for an all-accounts order, because it is not attributed to a single account — read `FAGROUP` for the group it was staged to. |
| `ACTION` | `SIDE` | BUY or SELL. |
| `QUANTITY` | `TOTALQUANTITY` | Total order quantity. `#N/A` in the cases `REMAINING` describes; it stays `#N/A`. |
| `ORDERTYPE` | `TYPE` | Order type (LMT, MKT, STP, …). |
| `LMTPRICE` | `LIMITPRICE` | Limit price. |
| `AUXPRICE` | `STOPPRICE` | Auxiliary / stop price. |
| `TIF` | `TIMEINFORCE` | Time in force. |
| `TRAILSTOPPRICE` | — | Trailing stop price. |
| `TRAILINGPERCENT` | — | Trailing percent. |
| `OCAGROUP` | — | One-cancels-all group name. |
| `OCATYPE` | — | One-cancels-all type (1, 2 or 3). #N/A when the order is not in a one-cancels-all group. |
| `DISPLAYSIZE` | — | Iceberg display size. |
| `OUTSIDERTH` | — | Allow fills outside regular trading hours. |
| `HIDDEN` | — | Hidden order flag. |
| `GOODAFTERTIME` | — | Good-after time. |
| `GOODTILLDATE` | — | Good-till date. |
| `ALLOWPREOPEN` | — | True when the order was placed with Allow Pre-Open set; #N/A otherwise (an unset flag is not sent on the wire, and TWS builds before ServerVersion 216 have no slot for it). |
| `SUBMITTER` | — | Order submitter. |
| `MODELCODE` | — | Model code. |
| `FAGROUP` | — | Financial-advisor group. |
| `FAMETHOD` | — | Financial-advisor allocation method. |
| `OPENCLOSE` | — | Open/close indicator. |
| `ALGOSTRATEGY` | — | Algo strategy name. |
| `ALGOPARAMS` | — | Algo parameters (semicolon-delimited tag=value). |
| `ORDREF` | `ORDERREF` | Order tag as staged — the engine's identity token is stripped before display. |
| `MINQTY` | — | Minimum fill quantity. |
| `PERCENTOFFSET` | — | Percent offset (relative/pegged orders). |
| `DISCRETIONARYAMT` | — | Discretionary amount. |
| `CASHQTY` | — | Cash quantity (monetary order size). |
| `LMTPRICEOFFSET` | — | Limit price offset. |
| `ACTIVESTARTTIME` | — | Order active-start time. |
| `ACTIVESTOPTIME` | — | Order active-stop time. |
| `BLOCKORDER` | — | Block order flag. #N/A on an order StreamXLS only ever saw as already complete, or one that completed while the connection was down (the completed-order feed does not carry this flag). |
| `SWEEPTOFILL` | — | Sweep-to-fill flag. |
| `ALLORNONE` | — | All-or-none flag. |
| `NOTHELD` | — | Not-held flag. |
| `SOLICITED` | — | Solicited flag. |
| `WHATIF` | — | What-if (margin preview) flag. #N/A on an order StreamXLS only ever saw as already complete, or one that completed while the connection was down (the completed-order feed does not carry this flag). |
| `INCLUDEOVERNIGHT` | — | Include-overnight flag. Returns TRUE when IBKR sets `IncludeOvernight` or, with TWS API 10.53.01 or later, `IncludeEarly`. #N/A on an order StreamXLS only ever saw as already complete, or one that completed while the connection was down (the completed-order feed does not carry this flag). |
| `CONID` | — | Contract ID. |
| `SYMBOL` | — | Underlying symbol. |
| `SECTYPE` | — | Security type. |
| `EXPIRY` | `LASTTRADEDATE` | Expiration date. |
| `STRIKE` | — | Option strike. #N/A for a contract that has none — a stock, future, forex or combo order. |
| `RIGHT` | — | Option right (C/P). |
| `MULTIPLIER` | — | Contract multiplier. |
| `EXCHANGE` | — | Exchange. |
| `PRIMARYEXCHANGE` | — | Primary exchange. |
| `CURRENCY` | — | Currency. |
| `LOCALSYMBOL` | — | Exchange-specific local symbol. |
| `TRADINGCLASS` | — | Trading class. |
| `COMBOLEGSDESCRIPTION` | — | The legs of a combo (BAG) order as TWS lists them, unchanged, for example `930970178\|1,930970301\|-1` for a combo that buys the first leg and sells the second. #N/A for a single-leg order. |
| `COMMISSIONANDFEES` | — | Commission and fees: the sum of IB's per-execution commission reports for the order. #N/A until every share filled so far has its report — for the whole order when part of it filled more than 7 days ago, or on an earlier day that TWS's Trade Log setting (Show trades for …) does not reach, and on IB Gateway for any earlier day; for combo orders; and for an advisor allocation whose executions TWS reports per sub-account. At a new fill the cell usually keeps its previous figure until the report arrives, typically within a second (for a moment it can show #N/A). |
| `MINCOMMISSIONANDFEES` | — | Minimum commission and fees. Reported only for a what-if (margin preview) order, which is the only kind that carries an estimate range; #N/A otherwise. |
| `MAXCOMMISSIONANDFEES` | — | Maximum commission and fees. Reported only for a what-if (margin preview) order, which is the only kind that carries an estimate range; #N/A otherwise. |
| `COMMISSIONANDFEESCURRENCY` | — | Currency of the commission/fees figures. |
| `MARGINCURRENCY` | — | Currency of the margin figures. |
| `INITMARGINBEFORE` | — | Initial margin before the order. |
| `MAINTMARGINBEFORE` | — | Maintenance margin before the order. |
| `EQUITYWITHLOANBEFORE` | — | Equity-with-loan before the order. |
| `INITMARGINCHANGE` | — | Initial-margin change from the order. |
| `MAINTMARGINCHANGE` | — | Maintenance-margin change from the order. |
| `EQUITYWITHLOANCHANGE` | — | Equity-with-loan change from the order. |
| `INITMARGINAFTER` | — | Initial margin after the order. |
| `MAINTMARGINAFTER` | — | Maintenance margin after the order. |
| `EQUITYWITHLOANAFTER` | — | Equity-with-loan after the order. |
| `REJECTREASON` | — | Rejection reason. |
| `COMPLETEDTIME` | — | Completion time. |
| `COMPLETEDSTATUS` | — | TWS-delivered terminal status string. |
| `FIRSTSEENUTC` | `FIRSTSEEN` | UTC time the engine first saw this order. |
| `LASTUPDATEUTC` | `LASTUPDATE` | UTC time of the most recent change to this order. |

`ORDERSTATUS` was retired (use `STATUS`, the live status field refreshed by every path); the TWS-delivered terminal status string remains available verbatim via `COMPLETEDSTATUS`.

After a lost connection, an order TWS reports in neither its open nor its completed orders when StreamXLS reconnects shows `Cancelled` ([section 7](#7-order-status-vocabulary)), and its fill fields show #N/A unless a status report after the reconnect delivered them. Every field that describes such an order and could have changed while the connection was down — its prices, time in force and other order settings, its routing, and its commission, margin, warning and rejection fields — shows #N/A too, until TWS lists the order again (in its open or completed orders). Those fields also show #N/A for an order StreamXLS next learns is filled or canceled without TWS describing it again, until TWS lists it among its completed orders, which StreamXLS then asks for once; the order size shows the one its reported fill counts imply. Either way, the order's account, side, submitter, IDs, symbol and other contract fields still show.

## 6. Deliberately-unsupported order properties

[Section 5](#5-order-read-fields) lists every order field you can read. This section lists the rest — each remaining TWS API order, contract, and order-state property, grouped by the reason it is not offered as a field. Nothing here was dropped by oversight: the test suite fails if a property in the TWS API is neither published as a field in [section 5](#5-order-read-fields) nor listed below with a reason. Asking for one of these names in a formula fails loud rather than leaving the cell blank.

### Unsupported — Order properties

- `Transmit`, `PostOnly`, `IgnoreOpenAuction` — Unreported booleans — TWS does not populate these flags on the open-order feed, so a cell could only show a fabricated default rather than the order's real setting, and a boolean has no way to report "unknown". `Transmit` would be the worst of it: an order still parked in TWS would look as though it were already working. Check the order in TWS itself.
- `Deactivate` — not offered as a field. Check the order in TWS itself.
- `TriggerMethod`, `OverridePercentageConstraints`, `Rule80A`, `Origin`, `ShortSaleSlot`, `DesignatedLocation`, `ExemptCode`, `OptOutSmartRouting`, `ProfessionalCustomer`, `ExtOperator` — Regulatory / routing / origin — compliance metadata, not a value a user reads back per order.
- `AuctionStrategy`, `StartingPrice`, `StockRefPrice`, `Delta`, `StockRangeLower`, `StockRangeUpper` — BOX / auction / stock-range price monitoring — niche order-entry modes.
- `Volatility`, `VolatilityType`, `ContinuousUpdate`, `ReferencePriceType`, `RandomizeSize`, `RandomizePrice` — Volatility / pegged-to-volatility family.
- `DeltaNeutralOrderType`, `DeltaNeutralAuxPrice`, `DeltaNeutralConId`, `DeltaNeutralSettlingFirm`, `DeltaNeutralClearingAccount`, `DeltaNeutralClearingIntent`, `DeltaNeutralOpenClose`, `DeltaNeutralShortSale`, `DeltaNeutralShortSaleSlot`, `DeltaNeutralDesignatedLocation` — Delta-neutral family — institutional order parameters with no clear per-cell meaning.
- `BasisPoints`, `BasisPointsType`, `RefFuturesConId` — EFP (exchange-for-physical) family + futures reference.
- `ScaleInitLevelSize`, `ScaleSubsLevelSize`, `ScalePriceIncrement`, `ScalePriceAdjustValue`, `ScalePriceAdjustInterval`, `ScaleProfitOffset`, `ScaleAutoReset`, `ScaleInitPosition`, `ScaleInitFillQty`, `ScaleRandomPercent`, `ScaleTable` — Scale-order family.
- `HedgeType`, `HedgeParam`, `HedgeMaxSize`, `DontUseAutoPriceForHedge` — Hedge family.
- `SettlingFirm`, `ClearingAccount`, `ClearingIntent`, `Shareholder`, `CustomerAccount` — Clearing / settling / account identifiers.
- `Mifid2DecisionMaker`, `Mifid2DecisionAlgo`, `Mifid2ExecutionTrader`, `Mifid2ExecutionAlgo` — MiFID 2 reporting fields.
- `AdjustedOrderType`, `TriggerPrice`, `AdjustedStopPrice`, `AdjustedStopLimitPrice`, `AdjustedTrailingAmount`, `AdjustableTrailingUnit` — Adjusted-stop family.
- `ReferenceContractId`, `IsPeggedChangeAmountDecrease`, `PeggedChangeAmount`, `ReferenceChangeAmount`, `ReferenceExchange` — Pegged-to-benchmark family.
- `MinTradeQty`, `MinCompeteSize`, `CompeteAgainstBestOffset`, `MidOffsetAtWhole`, `MidOffsetAtHalf` — IBKRATS / pegged-best family.
- `Conditions`, `ConditionsIgnoreRth`, `ConditionsCancelOrder`, `ConditionsIncludeOvernight` (TWS API 10.50.01 or later), `ConditionsIncludeEarly` (TWS API 10.53.01 or later) — Conditional-order family.
- `SmartComboRoutingParams`, `OrderComboLegs`, `OrderMiscOptions`, `Tier` — Collection / nested types — not cell-representable (AlgoParams *is* published as a read field, formatted explicitly).
- `FaPercentage` — FA allocation percentage; FAGROUP and FAMETHOD are available, this is not.
- `AlgoId` — internal algo identifier; ALGOSTRATEGY and ALGOPARAMS carry the detail you can read back.
- `AutoCancelDate` — auto-cancel date; niche order-entry option.
- `AutoCancelParent` — bracket auto-cancel flag; niche.
- `FilledQuantity` — a second filled-quantity value from a different feed; the FILLED read field is the authoritative one, so this duplicate is not offered.
- `ImbalanceOnly` — imbalance-only auction flag; niche.
- `RouteMarketableToBbo` — routing flag (bool?); niche.
- `ParentPermId` — parent's permId; PARENTID (parent orderId) is the published linkage.
- `AdvancedErrorOverride` — advanced-reject JSON passthrough; internal.
- `ManualOrderTime`, `ManualOrderIndicator` — manual-entry metadata.
- `BondAccruedInterest` — bond-only field.
- `Duration` — GTD duration seconds; niche.
- `PostToAts` — IBKRATS parking seconds; niche.
- `IsOmsContainer` — OMS ticket flag; niche.
- `DiscretionaryUpToLimitPrice` — D-peg conversion flag; niche.
- `UsePriceMgmtAlgo` — price-management algo flag (bool?); CTCI-only.
- `SeekPriceImprovement` — price-improvement flag (bool?); niche.
- `WhatIfType` — whatIf internal subtype.
- `SlOrderId`, `SlOrderType`, `PtOrderId`, `PtOrderType` — attached stop-loss / profit-taker child descriptors.

### Unsupported — Contract properties

- `LastTradeDate` — redundant with LastTradeDateOrContractMonth (EXPIRY); rarely populated on order contracts.
- `IncludeExpired` — a contract-query flag, not an order attribute.
- `SecIdType`, `SecId` — ISIN/CUSIP identifier metadata; not useful in a cell.
- `Description` — free-text contract description.
- `IssuerId` — issuer identifier.
- `ComboLegs` — collection/nested type — not cell-representable.
- `DeltaNeutralContract` — nested type — not cell-representable.

### Unsupported — Order-state properties

- `Status` — `ORDERSTATUS` was retired in favor of `STATUS`. Its underlying value is refreshed by only one of the paths that can move an order to a terminal state, so it could keep showing "Submitted" after an order had already filled or been canceled. `STATUS` is refreshed by every path, including the ones that infer a terminal state. A formula asking for `ORDERSTATUS` fails loud rather than returning a stale value, and the TWS-delivered terminal status string remains available verbatim via `COMPLETEDSTATUS`.
- `InitMarginBeforeOutsideRTH`, `MaintMarginBeforeOutsideRTH`, `EquityWithLoanBeforeOutsideRTH`, `InitMarginChangeOutsideRTH`, `MaintMarginChangeOutsideRTH`, `EquityWithLoanChangeOutsideRTH`, `InitMarginAfterOutsideRTH`, `MaintMarginAfterOutsideRTH`, `EquityWithLoanAfterOutsideRTH` — outside-regular-hours counterparts of the margin figures above; niche.
- `CommissionAndFees` — TWS's per-order figure, which counts only the fills of TWS's current session; the `COMMISSIONANDFEES` cell is built from IB's per-execution commission reports instead.
- `SuggestedSize` — whatIf sizing hint; niche.
- `OrderAllocations` — collection/nested type — not cell-representable.
- The following fields introduced in TWS API 10.53.01 are not yet available in StreamXLS: `AveragePrice`, `SubmittedQuantity`, `CurrentPrice`, `BrokerToClientAssignedNumber`, `ExchangeToFund`, `RecentSubmitModifyTime`, `SubmitTime`, `RoutingStrategy`, `AssignedTo`, `TrailingKey`, `CrossType`, `TicketOwnerSession`, `ScaleProgress`.

## 7. Order status vocabulary

Two kinds of cell report this vocabulary, and they differ on exactly one point — how they handle an API-side cancel. An `order` topic's `STATUS` cell passes TWS's status string through almost unchanged, including the two-L spellings `Cancelled` and `ApiCancelled`. Two values on that cell are engine-supplied rather than TWS-delivered: an order that leaves the open set with nothing left to fill shows `Filled`, and one TWS stops reporting with quantity remaining shows `Cancelled` — both in TWS's own spelling. A `StageOrder` cell reports the same names in TWS's own spelling, with one difference: it collapses a terminal `ApiCancelled` into `Cancelled`, so a staged cell shows a single cancel word. Every other value below shows the same on both.

| Status | Class | Meaning |
| --- | --- | --- |
| `ApiPending` | transient | Received by the API client but not yet sent to TWS. |
| `PendingSubmit` | active | Accepted by the API; transmission to TWS pending. |
| `PendingCancel` | active | Cancel requested; not yet confirmed by the destination. |
| `PreSubmitted` | active | Simulated order accepted, election criteria not yet met; also a default (deactivated) staged order waiting for your Submit in TWS. |
| `Submitted` | active | Accepted and working at the destination. |
| `Filled` | terminal | Completely filled. |
| `Cancelled` | terminal | Cancellation confirmed; a StageOrder cell shows the same word. |
| `ApiCancelled` | terminal | Canceled via the API before TWS acknowledged the order; a StageOrder cell collapses it to `Cancelled`. |
| `Inactive` | transient | Received but not currently active (e.g. rejected, or held at the destination). Not treated as final by StreamXLS; excluded from `OPENLISTCSV`. |
| `Unknown` | sentinel | StreamXLS's parse sentinel for an unrecognized status string — not a TWS status. |

A StageOrder cell publishes its own states before any TWS status arrives: `Sending` (the staging request is in flight), `Staged` (the request reached TWS without error; the order waits there for you to transmit it — the default deactivated shape then reports `PreSubmitted` within about a second, before any click, and only a `park=true` ticket stays `Staged`), and `Cancelled` (the terminal-cancel spelling described above). Reopening a workbook disarms a StageOrder cell rather than re-staging it: the cell shows a `Disarmed:` message and stages nothing. If the TWS order on the cell's order id stops carrying the identity tag StreamXLS stamped at staging (for example, the Order Ref field was edited in TWS), the cell shows an `Order identity unverifiable:` message and stops tracking that order id; check the order in TWS or track it with the orders topics.

## 8. Position, list, and option-definition fields

### Position fields

`=RTD("tws.rtd", , "position", "{accounts}", "{contract}", "{field}")` (the field is named, never inferred; `{accounts}` may be blank or `*`, or `All` in any case, for all accounts). Across multiple matched accounts, values aggregate (sizes and P&L sum; average cost is weighted by *absolute* size; contract-metadata fields return the matched contract when the spec resolves to a single contract ID, and fail loud with the same `Ambiguous position` error naming the matched contract IDs (or `Missing ConID` for a position TWS has not yet identified) when it resolves to more than one). A *partial* contract spec matters: in the aggregate (blank / `*` / CSV-accounts) form it aggregates across *every* contract it matches, whereas a single-account request does *not* aggregate — it must resolve to exactly one position. Adjusted and other non-standard-multiplier contracts roll into that same `Position` sum and `AverageCost` blend by raw contract count, even though `MarketValue` and the P&L fields already carry each contract's own multiplier; the tell is the `Multiplier` cell, which fails loud on the mismatch instead of picking one. A partial spec that matches several contracts in that account is ambiguous and fails loud (an `Ambiguous position` error naming the matched contract IDs, or `Missing ConID` for a position TWS has not yet identified) rather than returning an arbitrary one; the error clears on its own once the ambiguity resolves. Pin a single contract with enough contract detail, or `conid=`, for an unambiguous single-contract read. For a future, that means the contract's exact last-trade date as TWS reports it (`exp=YYYYMMDD`) — the YYYYMM contract-month form that resolves a futures market-data or `StageOrder` request does not match a position.

| Field | Aliases | Description |
| --- | --- | --- |
| `POSITION` | `QTY`, `QUANTITY`, `SHARES`, `SIZE` | Position quantity (shares/contracts); sums across accounts. |
| `AVERAGECOST` | `AVGCOST`, `COST` | Average cost as TWS reports it: per share for stocks; per contract, multiplier included, for options and futures (size-weighted across accounts). |
| `MARKETVALUE` | `VALUE` | Market value (sums across accounts). |
| `DAILYPNL` | `DPNL` | Daily P&L (sums across accounts). |
| `REALIZEDPNL` | `RPNL` | Realized P&L (sums across accounts). Shows #N/A on a holding TWS has sent no realized figure for — most holdings, most of a session: TWS appears to report a realized figure for a position only once that position has realized something during the current session, so on a book you have not traded today the whole column shows #N/A. An aggregate is all-or-nothing about it: if any one matched position is missing the figure the cell shows #N/A rather than totaling the rest, so a multi-account or multi-contract roll-up shows #N/A unless *every* matched holding has one. (That all-or-nothing rule governs every position field that rolls up a number — `MARKETVALUE`, `DAILYPNL`, `UNREALIZEDPNL` and `AVERAGECOST` too; `REALIZEDPNL` is where you meet it.) |
| `UNREALIZEDPNL` | `UPNL` | Unrealized P&L (sums across accounts). |
| `CONID` | `CONTRACTID` | Contract ID. |
| `SYMBOL` | `SYM` | Underlying symbol. |
| `SECTYPE` | `SEC`, `SECURITYTYPE` | Security type. |
| `STRIKE` | — | Option strike. #N/A on a contract that has none — a stock, future, forex or crypto position. |
| `RIGHT` | `PUTCALL` | Option right (C/P). |
| `EXPIRY` | `EXP`, `EXPIRATION`, `LASTTRADEDATEORCONTRACTMONTH` | Expiration date. |
| `EXCHANGE` | `EXCH` | Exchange. |
| `PRIMARYEXCH` | `PRIM`, `PRIMARY`, `PRIMARYEXCHANGE`, `PRIMEXCH` | Primary exchange. |
| `LOCALSYMBOL` | `LOC`, `LOCAL` | Exchange-specific local symbol. |
| `TRADINGCLASS` | `CLASS`, `TC` | Trading class. |
| `CURRENCY` | `CUR` | Currency. |
| `MULTIPLIER` | `MULT` | Contract multiplier. |

### Positions-list fields

`=RTD("tws.rtd", , "positions", "{accounts}", "{field}")` returns a list across positions (`{accounts}` may be blank or `*`, or `All` in any case, for all accounts).

| Field | Description |
| --- | --- |
| `SYMBOLSCSV` | Semicolon-delimited list of position contract specs. |
| `CONIDCSV` | Semicolon-delimited list of position contract IDs; a position that lacks a conid contributes the literal sentinel token `Missing ConID` (appended to the CSV, or standing alone as the whole value when no position has a conid). |

### Orders-list fields

`=RTD("tws.rtd", , "orders", "{accounts}", "{field}")` returns a list of order permIds (`{accounts}` may be blank or `*`, or `All` in any case, for all accounts).

An *account-filtered* list contains only the orders TWS attributes to one of the named accounts. An order submitted to an advisor *group* rather than a single account (TWS's `All` group, for instance) carries no account attribution on the wire, so it appears in the unfiltered list (blank or `*`, or `All`) and in no account-filtered one — the same reason `ACCOUNT` returns #N/A for it and `FAGROUP` names the group instead ([section 5](#5-order-read-fields)). The group's name is TWS's and is matched exactly; as an account filter, `All` in any case means every account.

| Field | Description |
| --- | --- |
| `LISTCSV` | All orders, including filled/canceled. |
| `OPENLISTCSV` | Active orders only (terminal statuses and Inactive excluded). |

### Option-definition fields

Requested like market data — an underlying contract plus a field name, e.g. `=RTD("tws.rtd", , "AAPL", "OPTIONSTRIKESCSV")`. Given an underlying contract, these enumerate its option chain.

**These fields aggregate every trading class TWS lists for the underlying** — weeklies alongside monthlies (`SPX` with `SPXW`) — and they cannot be narrowed to one class. `tc=` does not narrow them: the TWS chain request takes no trading class at all. Neither can the sheet: the returned dates and strikes carry no class marker, so nothing in the CSV says which class listed a given expiry or strike, and `STRIKESTEP` is the minimum increment across the whole aggregate — it can be finer than any single class uses. Treat all three as an answer about the underlying, and name the exact contract you want on the market-data formula that quotes it.

Exchange behaves differently from class. For a stock or index underlying the answer spans every exchange TWS reports. For a `FUT` or `FOP` underlying the chain request carries the spec's `exch=` when one is set — and `SMART` is not a futures routing exchange, so a futures underlying normally needs an explicit `exch=`. A spec that names the contract with `localsymbol` and no `exch=` sends no exchange at all, so that chain spans every exchange TWS reports.

`tc=` is not inert on these fields; it just cannot shorten the chain. When the underlying is named by symbol, the class is still sent while TWS resolves that symbol, so it can decide whether the cell resolves at all: a class that matches nothing fails the cell loud instead of returning a chain, and deleting a `tc=` that was disambiguating a dual-listed symbol gives `Ambiguous underlying`. Keep the `tc=` you need to *name* the underlying. When the underlying is named by `conid=`, the class is dropped entirely: it can neither narrow the chain nor fail the cell, and two cells differing only by `tc=` share one request.

| Field | Description |
| --- | --- |
| `OPTIONEXPIRATIONSCSV` | CSV of expiration dates that have listed options. |
| `OPTIONSTRIKESCSV` | CSV of strikes that have listed options. |
| `STRIKESTEP` | Smallest reported strike increment. |

## 9. Status and metadata fields

### Status fields

`=RTD("tws.rtd", , "status", "{field}")` reports connection state. These re-resolve on every heartbeat, so an already-subscribed formula tracks live changes. That covers the *value*, not the routing: the connection each status topic reads is chosen once, at first subscription (see [Connection arguments](#connection-arguments)).

Most of these fields answer for one connection. Seven do not — `ACTIVETOPICCOUNT`, `MARKETDATATYPE`, `CONFIGWARNINGS` and the four `UPDATE_*` fields report facts about StreamXLS as a whole, so they return the same value from every connection and a connection argument changes only which connection the cell binds to, never the answer.

| Field | Description |
| --- | --- |
| `ISCONNECTED` | 1 when the engine is connected to TWS (as far as it can tell), 0 when definitively not. |
| `CONNECTIONERROR` | Why this connection is failing, when StreamXLS knows — the sentence account, PnL, position and positions-list cells show under the default `TWS_RTD_ERROR_DISPLAY=MESSAGE`, without the `RTD error:` prefix; for example `TWS is not accepting API connections on port 7496 — start TWS or enable "ActiveX and Socket Clients" and check the socket port.` When TWS refuses the connection's client ID (error 326), it returns `Client ID N already in use; TWS refused this connection and may stop serving the other connection (see Known issues).`, which no cell shows (Known issues is in the [manual](manual.md#known-issues)). It shows under every `TWS_RTD_ERROR_DISPLAY` and `TWS_RTD_PRESERVE_ON_DISCONNECT` setting. While the connection is down and no reason is known, it returns `Not connected to TWS — StreamXLS is reconnecting.` Empty means no failure is known, not that the connection is up: it is also empty while the first connection attempt is still in progress, and `ISCONNECTED` answers whether the connection is up. During a TWS error 1100 it carries TWS's own text while `ISCONNECTED` can return 1. Give this field the same connection argument as the cells you are checking. License problems are reported by the `LICENSE_*` fields, not here; on a computer with no TWS API installed it shows the `TWSAPI_MESSAGE` text, as every per-connection status field does. |
| `ACTIVETOPICCOUNT` | How many distinct subscriptions StreamXLS currently holds. Two formulas that resolve to the same subscription — say `AAPL` and `AAPL@SMART` for the same field — count once between them, and that subscription leaves the count only when the last formula referring to it is gone. One count for StreamXLS as a whole, not per connection, and counted from subscription rather than from data arriving — so it does not fall when TWS disconnects. Status and metadata cells count themselves, and StageOrder is the one exception to sharing: each StageOrder formula is its own submission and counts separately. |
| `ACCOUNTSCSV` | Comma-separated managed account IDs from the connection handshake. |
| `LASTUPDATEUTC` | UTC timestamp of the last successful data update on this connection — stamped by every publish that carries data, market data, account, order and position alike — so it freezes during a market-data outage only on a connection whose formulas all ask for market data; anywhere else the other subscriptions keep it advancing. It is the time StreamXLS published, not the time TWS sent the value, so it cannot show a backlog: updates that arrive late still advance it. |
| `SERVERHEARTBEATUTC` | UTC timestamp of the server's most recent status pass. Excel's heartbeat usually drives it, but engine-side connection events stamp it too, and when the Excel heartbeat is disabled or raised above Excel's floor the server's own cadence takes over — so it measures StreamXLS running, not Excel calling, and never TWS liveness. |
| `SERVERVERSION` | This connection's negotiated TWS ServerVersion, or 'Not Connected'. |
| `MARKETDATATYPE` | Configured default market-data tier (1–4); distinct from the per-contract market-data field of the same name. |
| `MARKETDATASTATE` | Whether this connection's TWS version supports StreamXLS market data: Ok / TooOld / Unknown. It answers that one question and says nothing about whether data is flowing — it returns `Ok` right through a market-data outage. For flow, watch the quote cells themselves (`LASTTIME` on a contract that trades) and `MARKETDATAFARMS`, which may name the farm. `LASTUPDATEUTC` is stamped by every publish that carries data — market data, account, order or position — so it freezes during a market-data outage only on a connection whose formulas all ask for market data; anywhere else it keeps advancing on the other subscriptions. |
| `MARKETDATAMESSAGE` | The action to take when `MARKETDATASTATE` is TooOld; empty otherwise. Empty is not a statement that data is flowing — see `MARKETDATASTATE`. |
| `MARKETDATAFARMS` | Which market-data farms TWS has told this connection are broken, and since when (UTC) — one entry per farm, for example `usfarm down since 2026-08-16T13:45:09Z`. TWS connects to every market-data farm your entitlements touch, and it announces each one independently — so a farm named here is very often not one serving the contracts in your sheet, and StreamXLS deliberately changes no price because of it: this is an explanation to reach for when a quote looks frozen, not a verdict on any value. Empty means only that no uncleared farm-down report is outstanding — never that every farm is healthy. TWS clears an entry itself, by re-announcing that farm as OK or as dormant. Everything here is also cleared wholesale on a reconnect, and on TWS regaining its own connection to IB after an outage: in both cases a farm report from before the break describes a connection that no longer exists, and StreamXLS will not carry a claim it can no longer stand behind. A farm that is still down is re-announced, so it comes back with a fresh time. Historical-data farms are not reported: StreamXLS never requests historical data, so they cannot affect a value. |
| `ORDERDATASTATE` | Order-subsystem data state (see data-state values). |
| `LASTORDERLISTCHANGEUTC` | UTC time the order-list membership last changed — across every order the connection's API client sees, regardless of account (an orders-list account filter narrows the rendered CSV, not this timestamp). |
| `LASTORDERUPDATEUTC` | UTC time TWS last delivered order information that actually *changed* something — a poll that re-delivers identical orders does not advance it. Covers any order on the connection regardless of account (not scoped to the accounts in a given orders-list subscription). To tell "nothing happened" apart from "the order feed stopped", pair it with LASTORDERPOLLUTC. |
| `LASTORDERPOLLUTC` | UTC time the last complete open-orders response arrived from TWS, whether or not anything changed. Order-feed liveness: StreamXLS asks TWS at least every Order refresh interval (15s by default) on its own clock, so while the feed is healthy this keeps advancing; it freezes if TWS stops answering, which the change stamps above cannot show. |
| `POSITIONDATASTATE` | Position-subsystem data state (see data-state values). |
| `LASTPOSITIONLISTCHANGEUTC` | UTC time the position-list membership last changed — a contract entering or leaving the active set, not a size change or a price tick. Connection-wide (never scoped to one cell's account filter), and it advances only while position topics keep position data flowing. |
| `LASTPOSITIONUPDATEUTC` | UTC time of the last accepted position callback. Freshness, not change: unlike LASTORDERUPDATEUTC it advances even when the delivered values are identical. |
| `CONFIGWARNINGS` | Configuration and connection warnings, joined; empty when there are none. The configuration's validation warnings, and — while all 10 connections StreamXLS allows are in use — `StreamXLS connection limit (10) reached; in use:` followed by their keys as `host:port:clientId`, so you can find the duplicate or the typo that filled the limit. That line stays until Excel unloads StreamXLS (every StreamXLS formula removed, or Excel closed): nothing else frees a connection. With many long host names the line can exceed 255 characters; it shows whole in a plain cell — keep CONFIGWARNINGS out of array formulas. And, once StreamXLS has run out of memory, `StreamXLS ran out of memory N times since it started; …` (the full text is the notice itself) — the count of out-of-memory faults StreamXLS contained since it was loaded; the notice stays, its count rising with each new one, until Excel unloads StreamXLS. Last, while the log file you configured cannot be opened, `Log file could not be opened: <path> (<reason>); logging is off.` — it goes once StreamXLS opens the file. |
| `CONNECTIONKEY` | Which TWS *this* cell is actually reading, as `host:port:clientId`. It exists because a status formula carrying no connection argument can bind to a connection you never named — it piggybacks the sole connection when there is exactly one, and otherwise takes the default (see [Connection arguments](#connection-arguments)). Binding is per formula, not per sheet, so give this field the same connection argument as the cells you are checking. The client ID tracks automatic rotations; the host and port cannot change under a subscribed cell. If the cell had piggybacked the sole connection and a second connection has since been created, this field reports that instead — the binding is no longer meaningful, and every other status field on that formula reports the same. This is a report, not a connection argument: an automatically assigned client ID is not part of the connection's identity, so pasting the value back into a formula names a *different* connection. `#N/A` means the binding could not be determined. |
| `ROTATIONCOUNT` | Lifetime automatic client-ID rotations on this connection. |
| `UPDATE_AVAILABLE` | '1' when a newer release is available, '0' when an update check has run and found none, and `#N/A` when this computer has no completed update check on record (or the last one is more than two weeks old) — StreamXLS will not claim you are current on evidence it does not have. Re-checked live; `UPDATE_MESSAGE` says which case you are in. |
| `UPDATE_CRITICAL` | '1' when the available update is critical, '0' when it is not, `#N/A` on the same no-evidence terms as `UPDATE_AVAILABLE`. |
| `UPDATE_LATEST_VERSION` | Latest available version from the update check; empty when no newer version is known. |
| `UPDATE_MESSAGE` | Engine-composed update guidance message: empty when up to date, the update notice when one is available, and an explanation when the update status is unknown. |

### Data-state values

`OrderDataState` and `PositionDataState` take one of: `Disconnected`, `Idle`, `Requested`, `Receiving`, `Ready`.

### Metadata fields

Addressed by bare name (`=RTD("tws.rtd", , "VERSION")`). A metadata cell resolves once, when it is first subscribed. The `LICENSE_*` fields are the one exception: they re-resolve around the initial verification window (the non-blocking first evaluation), so a cell subscribed while entitlement was still verifying repaints once the definitive state lands. `LICENSE_*` and `TWSAPI_*` also repaint mid-session, without re-entry, when what they report changes — a trial running out, a subscription lapsing, an activation, or an installed TWS API that turns out to be incompatible when a connection is attempted. That re-verification is deliberately infrequent (about every 6 hours while the license grants data, about every 10 minutes once it does not, and about every 15 seconds while `LICENSE_STATE` returns `AssentRequired` — that one clears as soon as you accept the agreement in the Control Panel, and re-checking it costs no network call), so a license changed elsewhere normally reaches the formula at the next check rather than promptly. The installed TWS API itself is inspected once per Excel session, so installing or upgrading it takes effect on the next Excel restart. The build and `UPDATE_*` metadata fields resolve once at subscription and do not re-resolve. For a live-tracking view of update availability, use the `UPDATE_*` status fields above, which re-resolve every heartbeat.

| Field | Description |
| --- | --- |
| `VERSION` | Deployed product SemVer. |
| `BUILD_TIME` | UTC build timestamp of the deployed DLL. |
| `SERVER_PATH` | Filesystem location of the deployed DLL. |
| `CONFIGURATION` | Build configuration (Debug/Release). |
| `ASSEMBLY_NAME` | Executing assembly simple name. |
| `LICENSE_STATE` | License entitlement state. `AssentRequired` means no one has accepted the license agreement for this Windows account yet: open the StreamXLS Control Panel (Start menu → StreamXLS), read the agreement and click **I accept**. |
| `LICENSE_MESSAGE` | License status message. |
| `LICENSE_DAYS_REMAINING` | Trial days remaining; empty when not on trial, `#N/A` while a trial is running but its expiry date could not be read. |
| `TWSAPI_STATE` | TWS API binding state: `Ok` unless the TWS API is not found or fails to bind. |
| `TWSAPI_MESSAGE` | TWS-API binding message (actionable guidance). |
| `TWSAPI_VERSION` | Detected TWS-API version. |
| `UPDATE_AVAILABLE` | Update-available flag ('0'/'1'), or `#N/A` when no completed update check is on record for this computer. Resolved once at subscription. |
| `UPDATE_CRITICAL` | Update-critical flag ('0'/'1'), `#N/A` on the same terms. |
| `UPDATE_LATEST_VERSION` | Latest available version from the update check; empty when no newer version is known. |
| `UPDATE_MESSAGE` | Update guidance message from the update check, or an explanation when the update status is unknown. |

## 10. Account value keys

`=RTD("tws.rtd", , "account", "{account}", "{key}")` returns any account value TWS delivers for the account.

`{account}` may be blank or `*`, or `All` in any case, for the consolidated account: on an advisor login, the total TWS itself reports for every account under the advisor, not a sum StreamXLS computes; on a login with one account, that account. The bare P&L keys and `OPENPOSITIONCOUNT` are per account and show `ERROR_CONSOLIDATED_PNL` and `ERROR_CONSOLIDATED_OPEN_POSITION_COUNT` on it ([section 12](#12-cell-error-vocabulary)). With a currency, `UNREALIZEDPNL` and `REALIZEDPNL` show the consolidated account's own figure in that currency. If TWS refuses the consolidated request, finishes answering it with nothing that is your login's total, or reports two consolidated totals, the cells show `CONSOLIDATED_REFUSED_TEXT`, `CONSOLIDATED_NOT_SENT_TEXT` or `CONSOLIDATED_TWO_TOTALS_TEXT`.

Keys are case-insensitive and ignore spaces and underscores (other punctuation is significant), and are *not* a fixed list. Common keys:

| Key | Description |
| --- | --- |
| `NETLIQUIDATION` | Total account net liquidation value. |
| `TOTALCASHVALUE` | Total cash value. |
| `BUYINGPOWER` | Buying power. |
| `AVAILABLEFUNDS` | Funds available for trading. |
| `EXCESSLIQUIDITY` | Excess liquidity. |
| `GROSSPOSITIONVALUE` | Gross position value. |
| `EQUITYWITHLOANVALUE` | Equity with loan value. |
| `INITMARGINREQ` | Initial margin requirement. |
| `MAINTMARGINREQ` | Maintenance margin requirement. |

Engine-computed additions: `OPENPOSITIONCOUNT` (count of positions with a non-zero size or market value), `DAILYPNL`, `REALIZEDPNL`, and `UNREALIZEDPNL` (from the P&L feed). For some account types TWS never serves the account-level P&L feed — an advisor's master account holding only cash is one observed case — so those three keys stay `#N/A` for such an account; the per-position P&L fields still work. When TWS reports all three of an account's P&L figures as exactly 0 right after StreamXLS asks for them, those three keys show `#N/A` for a few seconds, then 0: TWS can send zeros before the real figures, and StreamXLS waits to see whether figures follow. With `TWS_RTD_PRESERVE_ON_DISCONNECT` on, the value from before the disconnect — or, for a workbook opened before the connection was up, the one it was saved with — stays on screen for those seconds instead. If TWS lists one of the account's holdings both with and without a ConID, `OPENPOSITIONCOUNT` shows `DUPLICATE_POSITION_TEXT` ([section 12](#12-cell-error-vocabulary)) instead of a number (`#N/A` under `TWS_RTD_ERROR_DISPLAY=NA`).

**A key this account does not report.** Because the key set is *not* a fixed list, StreamXLS cannot check the spelling when you write the formula — it asks TWS instead, and answers once TWS has answered. When TWS has finished sending an account's values, and has reported other keys for that account, a key that received nothing is named in the cell: `Account key 'NETLIQUIDATOIN' was not reported by TWS`. Until then the cell shows `#N/A`: a key whose values have simply not arrived yet is never flagged. Three different causes produce this message and, from outside TWS, they are indistinguishable — a misspelled key; a real key (including one listed on this page) that TWS does not report for *this* account type; and a key TWS reported earlier in the session but omitted from its latest download of the account (observed after a TWS connectivity-loss recovery). Either way the cell will not fill while that remains true, and the message clears itself when it stops being true: a later delivery replaces it with the value — or with `#N/A`, where the only data that arrived is under the key's `…ByCurrency` counterpart rather than the spelling your formula used. Never flagged: `cur=BASE` cells (see below), and `OPENPOSITIONCOUNT`, `DAILYPNL`, `REALIZEDPNL` and `UNREALIZEDPNL` asked for without a currency, which come from other feeds rather than from the account download. Like other formula-fix messages this text appears even under `TWS_RTD_ERROR_DISPLAY=NA`.

**Per-currency values.** Append a currency code as a trailing argument to request the per-currency breakdown (e.g. account, key, then `EUR`). Per-currency values require the TWS setting *Global Config > API > Settings > 'Use "$LEDGER-" prefix for per-currency keys.'* to be enabled; while it is disabled, affected cells fail loud with: `#LEDGER-DISABLED — enable TWS Global Config > API > Settings > 'Use "$LEDGER-" prefix for per-currency keys', then reconnect.`. While the setting is disabled the sentinel *also* poisons the affected *bare* (non-currency-suffixed) dual-class keys — the aggregates TWS delivers in both an account-level and a per-currency category (CashBalance, AccruedCash, RealizedPnL, UnrealizedPnL, StockMarketValue, and the other dual-class values). Without the prefix the engine cannot tell an account-level aggregate from a currency row, so those bare aggregates are ambiguous and fail loud too. Bare non-dual-class keys (e.g. NetLiquidation) are unaffected.

**Keys TWS reports only per currency.** With the prefix setting enabled, TWS reports a set of keys *only* inside the per-currency ledger and publishes no account-wide value for them — `AccountOrGroup` (which `AccountName` maps to), `Currency`, `RealCurrency`, `ExchangeRate`, `CashBalance`, `TotalCashBalance`, `NetLiquidationByCurrency`, `StockMarketValue`, `OptionMarketValue`, `FxCashBalance`, and the other per-currency balances. Asked for *with* a currency, such a key returns that currency's row (or `#N/A` if the account holds nothing in it). Asked for *without* one, what you get depends on the account:

- **One currency for that key** — the value. With a single currency there is nothing to aggregate, so that currency's figure is the account's. A currency sitting at exactly *zero* does not count as a second one (it adds nothing at any exchange rate), so an account that has zeroed out its other currencies keeps showing the value. Where TWS sends that one row *blank* — it does ship such rows on live accounts — the cell says so instead of showing nothing: `RTD error: TWS reported CRYPTOCURRENCY blank for USD on this account.` That is a TWS data condition rather than a formula to fix, so unlike the messages below it gives way to `#N/A` under `TWS_RTD_ERROR_DISPLAY=NA`, and it is replaced by the value as soon as TWS sends one. The same key asked for *with* that currency still returns an empty value: there the blank is the value TWS sent for the row you asked for.
- **Several currencies, one identical value in each** — that value. Keys like `AccountOrGroup` are a property *of* the account rather than a balance *in* a currency, so TWS repeats them verbatim in every currency row and the answer is unambiguous. Only non-numeric values qualify: several currencies agreeing on a *number* is not evidence (three rows of 5 does not make the account's figure 5), so a numeric key takes the message below.
- **`Currency` and `RealCurrency`, several currencies that disagree** — the account's currency codes as *text*, comma-separated and ascending with no spaces, e.g. `EUR,USD` (`TEXTSPLIT`-able). These two keys report a currency *identity* rather than an amount held in one, so where a single-currency account answers with that one ledger's code, a multi-currency account answers with the set — asking you to pick one would send you round a loop. Two caveats. A currency whose balance has gone to *zero* still has a ledger, so it is still listed here even though the money keys above have stopped counting it; and StreamXLS publishes the list only when TWS's own ledger confirms it (every currency's row names that currency, and the key is present in every one of the account's currency ledgers). When it does not, the cell shows the message below rather than a list that might be short or wrong.
- **Several currencies with different values** (any other key) — an actionable message naming the currencies that *are* available and asking you to add one, e.g. `RTD error: CASHBALANCE is reported per currency on this account; specify one to get its value — available: EUR, USD (e.g. "cur=EUR")`. StreamXLS never adds balances across currencies — a cross-currency total needs an exchange rate TWS did not send, so inventing one would put a fabricated number in your cell. Like other formula-fix messages, this text appears even under `TWS_RTD_ERROR_DISPLAY=NA`. The message re-renders as the currency set changes, and becomes a value if the account ends up with one currency for that key.
- **Not resolvable yet** — `#N/A`. These cells stay `#N/A` until TWS signals that it has finished sending the account, because mid-download a multi-currency account is indistinguishable from a single-currency one and showing one currency's figure as the account's would be worse than showing nothing. The same applies again after a reconnection or a TWS connectivity blip until the account has been re-sent.

All of the above describes a connection with the `$LEDGER-` setting *enabled*, which is the only regime in which the engine can tell a per-currency row from an account-level one. With the setting *disabled* these keys arrive indistinguishable from account level, so they take the disabled-state rules in the previous paragraph instead (the sentinel for the dual-class ones; `#N/A` for a bare key whose rows collide under two or more currency tags). Enable it: the cells refill at TWS's next account update, or at once on a reconnect.

The demo workbook includes a list of TWS-delivered account keys — open it from the StreamXLS Control Panel (*Open the demo workbook*); a copy ships in this repository at `../examples/StreamXLS.xlsm`.

## 11. Configuration keys

Configuration is read from environment variables, then a config file (`%LOCALAPPDATA%\StreamXLS\config.json`), then code defaults — environment wins. A malformed (non-numeric) value warns and falls back to the default. An out-of-range *integer* is *clamped* to the nearest in-range bound (with a warning), not dropped to the default — except where the minimum encodes a disabled mode (e.g. a below-minimum positions stale-timeout) and for the discrete selectors (market-data tier, port) and the TWS client ID, which warn and fall back to the default rather than clamp toward an unintended mode. All such warnings appear in the `CONFIGWARNINGS` status field.

Most of these are also editable — with their valid range and default in view — from the StreamXLS Control Panel Settings dialog, which writes the same config file. For the setting-name mapping and the rules that decide whether the Control Panel value or an environment variable wins, see [Advanced: environment variables](manual.md#advanced-environment-variables).

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `TWS_RTD_MARKET_DATA_TYPE` | 1–4 | 4 | Market-data tier to request (1 real-time, 2 frozen, 3 delayed, 4 delayed-frozen); delayed-frozen falls back gracefully without subscriptions. |
| `TWS_RTD_ERROR_DISPLAY` | MESSAGE / NA | MESSAGE | How TWS errors surface in cells (see error-display effect). |
| `TWS_RTD_PRESERVE_ON_DISCONNECT` | bool | false | false = fail loud (account/order/position/PnL values go #N/A on disconnect; account, PnL, position and positions-list cells show the connection's failure reason instead when StreamXLS knows it (under `TWS_RTD_ERROR_DISPLAY=MESSAGE`; under `NA`, only the reasons that name a fix) — see [section 12](#12-cell-error-vocabulary)); true keeps last-known values. On market data it applies to only `LAST` and `DELAYEDLAST`. |
| `TWS_RTD_DELAYED_ANNOTATION` | bool | false | When true, delayed-tier numeric values render as the text `150.25 (delayed)` instead of a bare number. Excel then ranks that text above any number, so `=IF(A1>100,…)` is silently TRUE and `SUM`/`MAX`/`AVERAGE`/`COUNTIF` skip the cell, while `+` arithmetic fails loud with `#VALUE!`; strip the suffix to recover the value with `=VALUE(SUBSTITUTE(A1," (delayed)",""))`. Annotation is presentation only. For a plain flag, read the `ISDELAYED` field instead. |
| `TWS_RTD_DIRECT_ROUTE_VENUES` | venue list | (empty) | US stock exchanges you hold a real-time exchange-direct market-data subscription for, separated by commas, semicolons or spaces (`NASDAQ,CBOE`; case and spacing do not matter). There is no wildcard — each venue is a separate assertion — and an entry that is not a US stock venue opts nothing in and is reported in `CONFIGWARNINGS`. A market-data formula that routes a US stock or warrant direct to a US stock venue *not* named here — `AAPL@NASDAQ`, `XYZ@NYSE/WAR/USD`, or a `conid=`/`loc=` whose `exch=` names a venue that carries no options — is refused with a message instead of being sent, because on an exchange your account is not entitled to, that one request makes TWS stop delivering that symbol's last price, size, volume and daily open/high/low/close until the session ends (in Excel and in TWS's own watchlists; pressing Ctrl+Alt+F in TWS clears it). On the eight venues IBKR also routes US options to — `AMEX`, `BATS`, `CBOE`, `EDGX`, `ISE`, `MEMX`, `PEARL`, `PHLX` — a `conid=`/`loc=` naming no security type is likelier to be an option than a stock and is left alone; write `sectype=STK` beside it to have a stock request refused there. The venues covered are the US stock venues IBKR publishes: the lit exchanges, plus its OTC books (`PINK`, `OTCLNKECN`, `ARCAEDGE`) and overnight exchange (`IBEOS`); and `OVERNIGHT` and `EARLY`, which are not on that list. SMART routing, every security type but stocks and warrants, non-USD contracts, and venues that are not US stock venues are all unaffected — write `AAPL` or `AAPL@SMART/NASDAQ/STK/USD` where you were naming an exchange for the listing rather than for the route. The list is read once, when Excel loads StreamXLS: after changing it, restart Excel. |
| `TWS_RTD_HOST` | host | 127.0.0.1 | Default TWS host when a formula names none. |
| `TWS_RTD_PORT` | 1–65535 | 7496 | Default TWS port when a formula names none (7496 = live TWS). |
| `TWS_RTD_CLIENT_ID` | int | auto | Fixed API client ID; unset auto-generates a unique ID per process. |
| `TWS_RTD_LOG_FILE` | path | (none) | Log-file path (supports env-var expansion), or an existing folder or a path ending in `\`: StreamXLS writes `StreamXLS.log` inside it; unset disables file logging. |
| `TWS_RTD_LOG_LEVEL` | enum | Info | Log verbosity threshold: None (or Off), Error, Warn (or Warning), Info, Debug, Trace, Verbose; an unrecognized value falls back to Info with a warning. Verbose adds a line per market-data tick (gigabytes on a busy sheet); Trace is the level support asks for. |
| `TWS_RTD_LOG_RETENTION_DAYS` | -1–365 | 5 | Days to retain rotated logs; -1 disables cleanup. |
| `TWS_RTD_THROTTLE_MS` | 0–10000 | 500 | Minimum interval between position-refresh requests (ms). |
| `TWS_RTD_ORDER_REFRESH_SECONDS` | 5–300 | 15 | Longest interval between order polls (seconds); StreamXLS polls at least this often, on its own clock, at every heartbeat setting, while TWS is answering (after each connect it first waits for TWS to answer its first open-orders request, up to 30s at a time). |
| `TWS_RTD_HEARTBEAT_INTERVAL_MS` | ≥15000 or -1 | (Excel default) | Overrides Excel's RTD heartbeat interval; -1 disables. StreamXLS runs a small clock of its own at every setting (the order poll and the re-arm of a dropped update). Setting -1, or any value above 15000, also moves the rest of the background work (reconnect, status stamps, the market-data liveness check, the license check) onto that clock, so none of it waits on a heartbeat you moved out of the way. |
| `TWS_RTD_POSITION_REQUEST_TIMEOUT_MS` | 0–120000 | 8000 | Positions watchdog: re-issue reqPositions when a snapshot stalls this long (0 disables, which also disables the reconnect-escalation below — it counts these re-requests). |
| `TWS_RTD_POSITION_REQUEST_MAX_RETRIES` | -1–20 | -1 | Max watchdog re-requests per stuck episode; -1 = unlimited. |
| `TWS_RTD_POSITION_STALE_TIMEOUT_MS` | 0–600000 | 30000 | Flip individual/aggregate position values and `OPENPOSITIONCOUNT` to #N/A after this long stuck (0 disables; negatives rejected). Independent of the request timeout. |
| `TWS_RTD_POSITION_RECONNECT_AFTER_RETRIES` | 0–100 | 4 | Force a full reconnect after this many futile re-requests (0 disables); inert when the request timeout is 0, since nothing counts the re-requests. The wait before each re-request doubles — 8s, 16s, 32s, then 60s — so at the defaults the reconnect follows about two minutes of silence from the positions stream, not 32 seconds. If you also set the stale timeout above to 0, nothing flips the cells to #N/A, and this wait becomes the only bound on how long a position cell can go on showing a pre-stall number: about two minutes if the connection has gone quiet, five minutes if it is still delivering other data (see the quiet window below). |
| `TWS_RTD_POSITION_ESCALATION_QUIET_MS` | 0–600000 | 15000 | Before forcing that reconnect, StreamXLS asks whether its own inbound data is running behind — because if it is, the missing position rows are queued rather than lost. Where the market-data liveness probe has timed a round trip within the last two probe windows, *that measurement* answers the question: a round trip at or above `TWS_RTD_MD_LIVENESS_RTT_WARN_MS` plus one probe window means the data really is behind, so the connection is left alone and the re-requests continue; a prompt round trip means the data is current and the rows are simply not being served, so the reconnect goes ahead. **This window is the fallback where no such measurement exists** — a workbook with no market-data formulas never probes, and the probe can be switched off: there, StreamXLS falls back to asking whether TWS delivered *anything at all* — any quote, any account or order message — within this window, and leaves the connection alone if it did. Either way the reason is written to the log once, and the wait is not open-ended: after five minutes without position data the reconnect happens regardless, so a connection that has quietly lost only its position stream is still repaired. Set 0 to reconnect on the re-request count alone, without any of these checks. Must be longer than the request timeout above. |
| `TWS_RTD_MD_LIVENESS_PROBE_MS` | 0–600000 | 20000 | Market-data liveness probe: how long a `reqCurrentTime` round trip may go unanswered on a socket reporting connected before that window counts as a miss. It also spaces the probes (one per window), and the probe runs only while market-data subscriptions exist. 0 disables it; a negative value is rejected (warns, falls back to the default) rather than clamped into the disabled mode. |
| `TWS_RTD_MD_LIVENESS_MISSES` | 0–20 | 2 | How many *consecutive* unanswered probes force a full reconnect — the recovery path out of a wedged-but-alive TWS socket, where `ISCONNECTED` stays 1 while quotes silently freeze at pre-wedge prices. Any reply — and any other inbound callback — resets the count, so neither a slow TWS nor a busy one triggers it; only a socket that delivers nothing at all does. 0 disables the probe, 1 is raised to the design minimum of 2, and a negative value is rejected (warns, falls back to the default). |
| `TWS_RTD_MD_LIVENESS_RTT_WARN_MS` | 0–600000 | 5000 | How long the liveness probe's round trip may take before the log says so. The probe already times how long TWS takes to answer, and that number is StreamXLS's own end-to-end delivery lag: when Excel is busy enough that the engine falls behind on the messages TWS has already sent, every value in the sheet is that far behind the market. A round trip at or above this threshold writes one warning, and one more when it recovers. It is also the bar the positions check above compares against, with one probe window added as margin (the round-trip measurement can come out one window high after a probe TWS never answered, and a decision that *suppresses* a reconnect carries that known error rather than trusting it). Set 0 for no warning — which also removes the round-trip evidence from that check, leaving it on the quiet window alone (the timing is still recorded at debug level). Inert when the probe is off. |
| `TWS_RTD_UPDATE_NOTIFY_MIN_MS` | 0–60000 | 0 | Minimum interval between UpdateNotify attempts (0 = no throttle). |
| `TWS_RTD_UPDATE_NOTIFY_PENDING_STALE_MS` | 500–60000 | 1000 | Window after which pending topics are considered stale. Smaller values are accepted but raised to 500 at runtime; values under 100 also draw a `CONFIGWARNINGS` line. |
| `STREAMXLS_TWSAPI_PATH` | path | (auto) | Override the TWS-API client location (directory or DLL); resolver reads env then config file. |
| `STREAMXLS_CONFIG_FILE` | path | %LOCALAPPDATA%\StreamXLS\config.json | Location of the optional config file; read from the environment only. |

### Retired configuration keys

These keys are recognized only to warn that they no longer have any effect:

- `TWS_RTD_ACCOUNT_VALUES_NA_ON_DISCONNECT` and `TWS_RTD_PNL_VALUES_NA_ON_DISCONNECT` — retired; use `TWS_RTD_PRESERVE_ON_DISCONNECT` instead.

### Connection arguments

A topic can name its TWS connection inline with these arguments (otherwise the default host/port are used). Defaults: host `127.0.0.1`, port `7496`.

`status` topics are the exception. A status topic carrying no connection argument piggybacks the sole connection when StreamXLS has exactly one; with two or more, or with none created yet, it takes the default instead (creating it if absent). The count is of connections *created* — every formula except the bare-name metadata fields creates one, a connection whose TWS never answers still counts, and none is removed before the session ends.

The piggyback holds only while one connection is all there is. If a second connection is ever created, a status cell that piggybacked stops answering and says so — `#AMBIGUOUS-CONNECTION`, naming the `host:port` it had been reading (a long host name is left out) — rather than keep reporting one connection out of several without saying which. It does not move to another connection, and re-entering the formula does not restore it: with two or more connections an argument-less status formula takes the default. Name the connection in every formula, status topics included. A cell that took the default keeps answering; so do `ACTIVETOPICCOUNT`, `MARKETDATATYPE`, `CONFIGWARNINGS` and the four `UPDATE_*` fields, whose answers never came from a connection. The `CONNECTIONKEY` status field reports the connection a status topic actually bound to, so the choice can be read rather than inferred.

| Argument | Meaning |
| --- | --- |
| `paper` | Paper-trading TWS (port 7497). |
| `gw` | IB Gateway, live (port 4001). |
| `gwpaper` | IB Gateway, paper (port 4002). |
| `host={host}` | Explicit host. |
| `port={port}` | Explicit port. |
| `clientid={id}` | Explicit API client ID. |
| `{host}:{port}` | Host and port in colon form. |

### Error-display effect

`TWS_RTD_ERROR_DISPLAY` selects how errors render: `MESSAGE` (default) shows the error text; `NA` shows Excel `#N/A`. It affects market-data error displays (every site that renders a market-data error honors the switch), the unconfirmed order status in [section 12](#12-cell-error-vocabulary), and an account value TWS sends blank for the account's only currency ([section 10](#10-account-value-keys)); license text and `#N/A` placeholders are unaffected, and so is the exchange-direct refusal described in [section 12](#12-cell-error-vocabulary), which reports a formula to fix rather than a market-data condition and therefore keeps its text under `NA`. The connection diagnosis ([section 12](#12-cell-error-vocabulary)) follows the switch: under `NA` with `TWS_RTD_PRESERVE_ON_DISCONNECT=false` an account, PnL, position or positions-list cell shows `#N/A` while its connection is failing, except the reasons that name a fix, and the `CONNECTIONERROR` status field returns the reason under both settings.

## 12. Cell error vocabulary

Errors surface in a cell as text prefixed `RTD error:` (with a trailing space). The account-key "was not reported" message ([section 10](#10-account-value-keys)) carries no prefix. For *market-data* subscription errors, for `ERROR_ORDER_STATUS_READ_ONLY_UNCONFIRMED` and `DUPLICATE_POSITION_TEXT` below, and for the connection diagnosis described after the table (except the reasons named there), `TWS_RTD_ERROR_DISPLAY=NA` renders them as Excel `#N/A` instead (see [section 11](#11-configuration-keys)); the rest of the messages below are always text. A cell also shows Excel `#N/A` (VBA's `xlErrNA`, error number 2042) when data is unavailable or has been failed loud. Delayed values, when annotation is on, render as '150.25 (delayed)'. Notable messages:

| Constant | Message |
| --- | --- |
| `ERROR_PREFIX` | RTD error: |
| `ERROR_MAX_TICKERS` | Max tickers reached: TWS's market-data subscription limit is full. Reduce the number of market-data cells for this to stream. |
| `ERROR_MARKET_DATA_NOT_SUBSCRIBED` | Requested market data is not subscribed. |
| `ERROR_CONTRACT_REQUIRED` | Contract description is required for 'position' topics. Use 'positions' (plural) for position lists. |
| `ERROR_ACCOUNT_CODE_REQUIRED` | Name an account — or leave it blank, or write *, for the consolidated total — then a key. |
| `ERROR_ACCOUNT_VALUE_KEY_REQUIRED` | Account value key is required. |
| `ERROR_CONSOLIDATED_PNL` | Consolidated P&L is not available from TWS's API — name an account for its P&L. |
| `ERROR_CONSOLIDATED_OPEN_POSITION_COUNT` | OpenPositionCount is counted per account — name one, or count the positions list. |
| `CONSOLIDATED_REFUSED_TEXT` | TWS refused the consolidated (all-accounts) request for this login — name an account. |
| `CONSOLIDATED_NOT_SENT_TEXT` | TWS sent no consolidated total for this login — name an account. |
| `CONSOLIDATED_TWO_TOTALS_TEXT` | This login reports two consolidated totals (two advisors), so the consolidated account shows neither — name an account. |
| `ERROR_MARKET_DATA_FIELD_REQUIRED` | Market data field is required (e.g., LAST, BID, ASK). Every formula names its field. See streamxls.com/docs-reference for supported fields. |
| `ERROR_ORDER_FIELD_REQUIRED` | Order field is required (e.g., STATUS, FILLED, AVGFILLPRICE). Every formula names its field. See streamxls.com/docs-reference for supported order fields. |
| `ERROR_POSITION_FIELD_REQUIRED` | Position field is required (e.g., POSITION, MARKETVALUE, UNREALIZEDPNL). Every formula names its field. See streamxls.com/docs-reference for supported position fields. |
| `ERROR_STATUS_FIELD_REQUIRED` | Status field is required. |
| `ERROR_METADATA_FIELD_REQUIRED` | Metadata field is required. |
| `ERROR_POSITIONS_FIELD_REQUIRED` | Positions field is required (e.g., SymbolsCsv, ConIdCsv). |
| `ERROR_POSITIONS_FIELD_INVALID` | Positions field is invalid. Expected SymbolsCsv or ConIdCsv. |
| `ERROR_INVALID_ACCOUNT_CODE` | Invalid account number |
| `ERROR_FORMULA_CORRUPTED` | Formula corrupted; please re-enter. |
| `ERROR_SYMBOL_IS_ERROR_TEXT` | This formula's symbol is an error message from another cell — it fills in once that cell shows a value. |
| `ERROR_ORDER_STATUS_READ_ONLY_UNCONFIRMED` | final status unconfirmed — TWS's Read-Only API refuses completed orders; uncheck it and reconnect |
| `DUPLICATE_POSITION_TEXT` | TWS listed a holding twice (with and without a ConID). Send us the file %LOCALAPPDATA%\StreamXLS\duplicate-position.txt |
| `PAPER_DISCLAIMER_TEXT` | TWS's paper-trading API notice is not accepted — accept it in TWS (StreamXLS connects on its next retry). |
| `TWS_REFUSED_CONNECTION_TEXT` | TWS refused the API connection — in TWS enable "ActiveX and Socket Clients" and check the socket port. |
| `HOST_NOT_FOUND_TEXT` | Cannot find the computer named in host= (or TWS_RTD_HOST) — check the host name and your network connection. |
| `TWS_SOCKET_PORT_RESET_TEXT` | TWS reset its API socket port and dropped the connection — StreamXLS reconnects on its own. |
| `TWS_NOT_CONNECTED_TEXT` | Not connected to TWS — check that TWS is running (StreamXLS reconnects on its own). |
| `TWS_ALREADY_CONNECTED_TEXT` | TWS reported this API connection as already open — restart Excel to reset it. |
| `CONNECTION_PORT_INVALID_TEXT` | The formula's port= is not a valid port — use a whole number from 1 to 65535. |
| `CONNECTION_CLIENT_ID_INVALID_TEXT` | The formula's client ID is not valid — use a whole number from 0 to 2147483646 (e.g. clientid=1). |
| `CONNECTION_ARGUMENT_UNDERSCORE_TEXT` | A connection argument contains "\_" — remove it (for a host name with "\_" use its IP address). |
| `CONNECTION_HOST_HAS_PORT_TEXT` | The host in host= (or TWS_RTD_HOST) contains a port. List port separately (e.g. port=7497). |
| `CONNECTION_SETUP_FAILED_TEXT` | StreamXLS could not set up this TWS connection — restart Excel. |

The connection diagnosis: while a connection is failing and StreamXLS knows why, account, PnL, position and positions-list cells show the reason instead of `#N/A` — one of the connection messages above (`TWS_REFUSED_CONNECTION_TEXT` when TWS answered and refused the API connection); `TWS is not accepting API connections on port {port} — start TWS or enable "ActiveX and Socket Clients" and check the socket port.` when nothing accepted it (TWS not running, its API off, or a port TWS is not listening on), naming the port dialed; or TWS's own text for its error 1100, or for an error 2110 at connect (TWS lost its link to IBKR). Under `TWS_RTD_ERROR_DISPLAY=MESSAGE` (the default) it shows only while `TWS_RTD_PRESERVE_ON_DISCONNECT=false` (the default), and the values update when the connection recovers. Under `NA` those cells show `#N/A` instead, except for `CONNECTION_PORT_INVALID_TEXT`, `CONNECTION_CLIENT_ID_INVALID_TEXT`, `CONNECTION_ARGUMENT_UNDERSCORE_TEXT`, `CONNECTION_HOST_HAS_PORT_TEXT`, `HOST_NOT_FOUND_TEXT` and `PAPER_DISCLAIMER_TEXT`, which name a fix and keep their text. The `CONNECTIONERROR` status field ([section 9](#9-status-and-metadata-fields)) returns the reason, without the prefix, under every setting. The exception is a connection StreamXLS cannot use, because of a connection argument or the `TWS_RTD_HOST` default (`CONNECTION_PORT_INVALID_TEXT`, `CONNECTION_CLIENT_ID_INVALID_TEXT`, `CONNECTION_ARGUMENT_UNDERSCORE_TEXT`, `CONNECTION_HOST_HAS_PORT_TEXT`): StreamXLS never connects with it, so every cell on that connection, other than a status field, shows the reason under every setting. When `TWS_RTD_HOST` is the cause, that is every cell whose formula names no host. A StageOrder cell in a reopened workbook shows its `Disarmed:` message instead. Otherwise, order, option-definition and market-data cells are unaffected.

Six further fail-loud cell values are composed at the moment they are needed rather than fixed strings, so they are described here instead of tabled above. The account per-currency misconfiguration sentinel (see [section 10](#10-account-value-keys)). The exchange-direct refusal, which opens `Exchange-direct data for` and then names the venue, what a request there can do to your TWS session, and the remedies — the plain symbol (`exch=SMART` for a warrant, and for a `conid=` or `loc=` formula), or naming the venue in `TWS_RTD_DIRECT_ROUTE_VENUES` (see [section 11](#11-configuration-keys)); for a stock on a venue that also carries options it adds how to write an index, when the text is short enough. It is shown as text even under `TWS_RTD_ERROR_DISPLAY=NA`: it reports a formula to fix, not a market-data condition, and `#N/A` would suggest "TWS has no value for this". The extra-argument message, which opens `Unexpected extra argument` and then names the argument and the field the formula did resolve to, and says that the formula takes that one field and no account or contract: a `status` field answers for the connection as a whole and a metadata field for StreamXLS as a whole — name one field per formula (see [Resolution order](#resolution-order)). The same opening is used when a `position`, `positions`, `order`, `orders`, or `account` formula carries one argument more than it has a place for: the message then names that argument and the ways to write a connection (`paper`, `gw`, `gwpaper`, `port=NNNN`). A `TRUE` or `FALSE` there is ignored. `#AMBIGUOUS-CONNECTION`, which a `status` cell carrying no connection argument publishes once it can no longer say which connection it means — it had piggybacked the sole connection, and a second connection has since been created. The text names the `host:port` it had been reading (a long host name is left out) and the remedy: add a connection argument. See [Connection arguments](#connection-arguments). The passed-over connection argument message, which opens `An earlier argument already sets the` and then names the part (host, port, or client ID) and the text that would be ignored: a connection argument set a part that an earlier argument had already set, and either carried more text or named a different host or port. It is shown as text even under `TWS_RTD_ERROR_DISPLAY=NA`. See [Connection arguments](#connection-arguments). And the not-on-this-login message a positions-list or orders-list cell shows when its account filter names an account your login does not hold, once the login's account list has arrived: `Account '{account}' is not on this login — leave the account blank for every account.` It names one such account; without it the list would be empty, which looks like "no positions" or "no orders".
