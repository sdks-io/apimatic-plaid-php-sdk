
# Unofficial Currency Code List

List of unofficial currency codes

*This model accepts additional fields of type array.*

## Structure

`UnofficialCurrencyCodeList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ada` | `string` | Required | Cardano | getAda(): string | setAda(string ada): void |
| `bat` | `string` | Required | Basic Attention Token | getBat(): string | setBat(string bat): void |
| `bch` | `string` | Required | Bitcoin Cash | getBch(): string | setBch(string bch): void |
| `bnb` | `string` | Required | Binance Coin | getBnb(): string | setBnb(string bnb): void |
| `btc` | `string` | Required | Bitcoin | getBtc(): string | setBtc(string btc): void |
| `btg` | `string` | Required | Bitcoin Gold | getBtg(): string | setBtg(string btg): void |
| `cnh` | `string` | Required | Chinese Yuan (offshore) | getCnh(): string | setCnh(string cnh): void |
| `dash` | `string` | Required | Dash | getDash(): string | setDash(string dash): void |
| `doge` | `string` | Required | Dogecoin | getDoge(): string | setDoge(string doge): void |
| `etc` | `string` | Required | Ethereum Classic | getEtc(): string | setEtc(string etc): void |
| `eth` | `string` | Required | Ethereum | getEth(): string | setEth(string eth): void |
| `gbx` | `string` | Required | Pence sterling, i.e. British penny | getGbx(): string | setGbx(string gbx): void |
| `lsk` | `string` | Required | Lisk | getLsk(): string | setLsk(string lsk): void |
| `neo` | `string` | Required | Neo | getNeo(): string | setNeo(string neo): void |
| `omg` | `string` | Required | OmiseGO | getOmg(): string | setOmg(string omg): void |
| `qtum` | `string` | Required | Qtum | getQtum(): string | setQtum(string qtum): void |
| `usdt` | `string` | Required | TehterUS | getUsdt(): string | setUsdt(string usdt): void |
| `xlm` | `string` | Required | Stellar Lumen | getXlm(): string | setXlm(string xlm): void |
| `xmr` | `string` | Required | Monero | getXmr(): string | setXmr(string xmr): void |
| `xrp` | `string` | Required | Ripple | getXrp(): string | setXrp(string xrp): void |
| `zec` | `string` | Required | Zcash | getZec(): string | setZec(string zec): void |
| `zrx` | `string` | Required | 0x | getZrx(): string | setZrx(string zrx): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ADA": "ADA4",
  "BAT": "BAT8",
  "BCH": "BCH8",
  "BNB": "BNB4",
  "BTC": "BTC0",
  "BTG": "BTG6",
  "CNH": "CNH6",
  "DASH": "DASH4",
  "DOGE": "DOGE4",
  "ETC": "ETC0",
  "ETH": "ETH6",
  "GBX": "GBX8",
  "LSK": "LSK4",
  "NEO": "NEO8",
  "OMG": "OMG6",
  "QTUM": "QTUM8",
  "USDT": "USDT8",
  "XLM": "XLM2",
  "XMR": "XMR0",
  "XRP": "XRP0",
  "ZEC": "ZEC4",
  "ZRX": "ZRX8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

