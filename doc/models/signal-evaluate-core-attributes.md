
# Signal Evaluate Core Attributes

The core attributes object contains additional data that can be used to assess the ACH return risk, such as past ACH return events, balance/transaction history, the Item’s connection history in the Plaid network, and identity change history.

*This model accepts additional fields of type array.*

## Structure

`SignalEvaluateCoreAttributes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unauthorizedTransactionsCount7D` | `?int` | Optional | We parse and analyze historical transaction metadata to identify the number of possible past returns due to unauthorized transactions over the past 7 days from the account that will be debited. | getUnauthorizedTransactionsCount7D(): ?int | setUnauthorizedTransactionsCount7D(?int unauthorizedTransactionsCount7D): void |
| `unauthorizedTransactionsCount30D` | `?int` | Optional | We parse and analyze historical transaction metadata to identify the number of possible past returns due to unauthorized transactions over the past 30 days from the account that will be debited. | getUnauthorizedTransactionsCount30D(): ?int | setUnauthorizedTransactionsCount30D(?int unauthorizedTransactionsCount30D): void |
| `unauthorizedTransactionsCount60D` | `?int` | Optional | We parse and analyze historical transaction metadata to identify the number of possible past returns due to unauthorized transactions over the past 60 days from the account that will be debited. | getUnauthorizedTransactionsCount60D(): ?int | setUnauthorizedTransactionsCount60D(?int unauthorizedTransactionsCount60D): void |
| `unauthorizedTransactionsCount90D` | `?int` | Optional | We parse and analyze historical transaction metadata to identify the number of possible past returns due to unauthorized transactions over the past 90 days from the account that will be debited. | getUnauthorizedTransactionsCount90D(): ?int | setUnauthorizedTransactionsCount90D(?int unauthorizedTransactionsCount90D): void |
| `nsfOverdraftTransactionsCount7D` | `?int` | Optional | We parse and analyze historical transaction metadata to identify the number of possible past returns due to non-sufficient funds/overdrafts over the past 7 days from the account that will be debited. | getNsfOverdraftTransactionsCount7D(): ?int | setNsfOverdraftTransactionsCount7D(?int nsfOverdraftTransactionsCount7D): void |
| `nsfOverdraftTransactionsCount30D` | `?int` | Optional | We parse and analyze historical transaction metadata to identify the number of possible past returns due to non-sufficient funds/overdrafts over the past 30 days from the account that will be debited. | getNsfOverdraftTransactionsCount30D(): ?int | setNsfOverdraftTransactionsCount30D(?int nsfOverdraftTransactionsCount30D): void |
| `nsfOverdraftTransactionsCount60D` | `?int` | Optional | We parse and analyze historical transaction metadata to identify the number of possible past returns due to non-sufficient funds/overdrafts over the past 60 days from the account that will be debited. | getNsfOverdraftTransactionsCount60D(): ?int | setNsfOverdraftTransactionsCount60D(?int nsfOverdraftTransactionsCount60D): void |
| `nsfOverdraftTransactionsCount90D` | `?int` | Optional | We parse and analyze historical transaction metadata to identify the number of possible past returns due to non-sufficient funds/overdrafts over the past 90 days from the account that will be debited. | getNsfOverdraftTransactionsCount90D(): ?int | setNsfOverdraftTransactionsCount90D(?int nsfOverdraftTransactionsCount90D): void |
| `daysSinceFirstPlaidConnection` | `?int` | Optional | The number of days since the first time the Item was connected to an application via Plaid | getDaysSinceFirstPlaidConnection(): ?int | setDaysSinceFirstPlaidConnection(?int daysSinceFirstPlaidConnection): void |
| `plaidConnectionsCount7D` | `?int` | Optional | The number of times the Item has been connected to applications via Plaid over the past 7 days | getPlaidConnectionsCount7D(): ?int | setPlaidConnectionsCount7D(?int plaidConnectionsCount7D): void |
| `plaidConnectionsCount30D` | `?int` | Optional | The number of times the Item has been connected to applications via Plaid over the past 30 days | getPlaidConnectionsCount30D(): ?int | setPlaidConnectionsCount30D(?int plaidConnectionsCount30D): void |
| `totalPlaidConnectionsCount` | `?int` | Optional | The total number of times the Item has been connected to applications via Plaid | getTotalPlaidConnectionsCount(): ?int | setTotalPlaidConnectionsCount(?int totalPlaidConnectionsCount): void |
| `isSavingsOrMoneyMarketAccount` | `?bool` | Optional | Indicates if the ACH transaction funding account is a savings/money market account | getIsSavingsOrMoneyMarketAccount(): ?bool | setIsSavingsOrMoneyMarketAccount(?bool isSavingsOrMoneyMarketAccount): void |
| `totalCreditTransactionsAmount10D` | `?float` | Optional | The total credit (inflow) transaction amount over the past 10 days from the account that will be debited | getTotalCreditTransactionsAmount10D(): ?float | setTotalCreditTransactionsAmount10D(?float totalCreditTransactionsAmount10D): void |
| `totalDebitTransactionsAmount10D` | `?float` | Optional | The total debit (outflow) transaction amount over the past 10 days from the account that will be debited | getTotalDebitTransactionsAmount10D(): ?float | setTotalDebitTransactionsAmount10D(?float totalDebitTransactionsAmount10D): void |
| `p50CreditTransactionsAmount28D` | `?float` | Optional | The 50th percentile of all credit (inflow) transaction amounts over the past 28 days from the account that will be debited | getP50CreditTransactionsAmount28D(): ?float | setP50CreditTransactionsAmount28D(?float p50CreditTransactionsAmount28D): void |
| `p50DebitTransactionsAmount28D` | `?float` | Optional | The 50th percentile of all debit (outflow) transaction amounts over the past 28 days from the account that will be debited | getP50DebitTransactionsAmount28D(): ?float | setP50DebitTransactionsAmount28D(?float p50DebitTransactionsAmount28D): void |
| `p95CreditTransactionsAmount28D` | `?float` | Optional | The 95th percentile of all credit (inflow) transaction amounts over the past 28 days from the account that will be debited | getP95CreditTransactionsAmount28D(): ?float | setP95CreditTransactionsAmount28D(?float p95CreditTransactionsAmount28D): void |
| `p95DebitTransactionsAmount28D` | `?float` | Optional | The 95th percentile of all debit (outflow) transaction amounts over the past 28 days from the account that will be debited | getP95DebitTransactionsAmount28D(): ?float | setP95DebitTransactionsAmount28D(?float p95DebitTransactionsAmount28D): void |
| `daysWithNegativeBalanceCount90D` | `?int` | Optional | The number of days within the past 90 days when the account that will be debited had a negative end-of-day available balance | getDaysWithNegativeBalanceCount90D(): ?int | setDaysWithNegativeBalanceCount90D(?int daysWithNegativeBalanceCount90D): void |
| `p90EodBalance30D` | `?float` | Optional | The 90th percentile of the end-of-day available balance over the past 30 days of the account that will be debited | getP90EodBalance30D(): ?float | setP90EodBalance30D(?float p90EodBalance30D): void |
| `p90EodBalance60D` | `?float` | Optional | The 90th percentile of the end-of-day available balance over the past 60 days of the account that will be debited | getP90EodBalance60D(): ?float | setP90EodBalance60D(?float p90EodBalance60D): void |
| `p90EodBalance90D` | `?float` | Optional | The 90th percentile of the end-of-day available balance over the past 90 days of the account that will be debited | getP90EodBalance90D(): ?float | setP90EodBalance90D(?float p90EodBalance90D): void |
| `p10EodBalance30D` | `?float` | Optional | The 10th percentile of the end-of-day available balance over the past 30 days of the account that will be debited | getP10EodBalance30D(): ?float | setP10EodBalance30D(?float p10EodBalance30D): void |
| `p10EodBalance60D` | `?float` | Optional | The 10th percentile of the end-of-day available balance over the past 60 days of the account that will be debited | getP10EodBalance60D(): ?float | setP10EodBalance60D(?float p10EodBalance60D): void |
| `p10EodBalance90D` | `?float` | Optional | The 10th percentile of the end-of-day available balance over the past 90 days of the account that will be debited | getP10EodBalance90D(): ?float | setP10EodBalance90D(?float p10EodBalance90D): void |
| `availableBalance` | `?float` | Optional | Available balance, as of the `balance_last_updated` time. The available balance is the current balance less any outstanding holds or debits that have not yet posted to the account. | getAvailableBalance(): ?float | setAvailableBalance(?float availableBalance): void |
| `currentBalance` | `?float` | Optional | Current balance, as of the `balance_last_updated` time. The current balance is the total amount of funds in the account. | getCurrentBalance(): ?float | setCurrentBalance(?float currentBalance): void |
| `balanceLastUpdated` | `?DateTime` | Optional | Timestamp in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format (YYYY-MM-DDTHH:mm:ssZ) indicating the last time that the balance for the given account has been updated. | getBalanceLastUpdated(): ?\DateTime | setBalanceLastUpdated(?\DateTime balanceLastUpdated): void |
| `phoneChangeCount28D` | `?int` | Optional | The number of times the account's phone numbers on file have changed over the past 28 days | getPhoneChangeCount28D(): ?int | setPhoneChangeCount28D(?int phoneChangeCount28D): void |
| `phoneChangeCount90D` | `?int` | Optional | The number of times the account's phone numbers on file have changed over the past 90 days | getPhoneChangeCount90D(): ?int | setPhoneChangeCount90D(?int phoneChangeCount90D): void |
| `emailChangeCount28D` | `?int` | Optional | The number of times the account's email addresses on file have changed over the past 28 days | getEmailChangeCount28D(): ?int | setEmailChangeCount28D(?int emailChangeCount28D): void |
| `emailChangeCount90D` | `?int` | Optional | The number of times the account's email addresses on file have changed over the past 90 days | getEmailChangeCount90D(): ?int | setEmailChangeCount90D(?int emailChangeCount90D): void |
| `addressChangeCount28D` | `?int` | Optional | The number of times the account's addresses on file have changed over the past 28 days | getAddressChangeCount28D(): ?int | setAddressChangeCount28D(?int addressChangeCount28D): void |
| `addressChangeCount90D` | `?int` | Optional | The number of times the account's addresses on file have changed over the past 90 days | getAddressChangeCount90D(): ?int | setAddressChangeCount90D(?int addressChangeCount90D): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "unauthorized_transactions_count_7d": 214,
  "unauthorized_transactions_count_30d": 98,
  "unauthorized_transactions_count_60d": 22,
  "unauthorized_transactions_count_90d": 138,
  "nsf_overdraft_transactions_count_7d": 70,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

