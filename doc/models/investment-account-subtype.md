
# Investment Account Subtype

An investment account. Supported products for `investment` accounts are: Balance and Investments.

*This model accepts additional fields of type array.*

## Structure

`InvestmentAccountSubtype`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `m529A` | `string` | Required | Tax-advantaged college savings and prepaid tuition 529 plans (US) | getM529A(): string | setM529A(string m529A): void |
| `m401A` | `string` | Required | Employer-sponsored money-purchase 401(a) retirement plan (US) | getM401A(): string | setM401A(string m401A): void |
| `m401K` | `string` | Required | Standard 401(k) retirement account (US) | getM401K(): string | setM401K(string m401K): void |
| `m403B` | `string` | Required | 403(b) retirement savings account for non-profits and schools (US) | getM403B(): string | setM403B(string m403B): void |
| `m457B` | `string` | Required | Tax-advantaged deferred-compensation 457(b) retirement plan for governments and non-profits (US) | getM457B(): string | setM457B(string m457B): void |
| `brokerage` | `string` | Required | Standard brokerage account | getBrokerage(): string | setBrokerage(string brokerage): void |
| `cashIsa` | `string` | Required | Individual Savings Account (ISA) that pays interest tax-free (UK) | getCashIsa(): string | setCashIsa(string cashIsa): void |
| `educationSavingsAccount` | `string` | Required | Tax-advantaged Coverdell Education Savings Account (ESA) (US) | getEducationSavingsAccount(): string | setEducationSavingsAccount(string educationSavingsAccount): void |
| `fixedAnnuity` | `string` | Required | Fixed annuity | getFixedAnnuity(): string | setFixedAnnuity(string fixedAnnuity): void |
| `gic` | `string` | Required | Guaranteed Investment Certificate (Canada) | getGic(): string | setGic(string gic): void |
| `healthReimbursementArrangement` | `string` | Required | Tax-advantaged Health Reimbursement Arrangement (HRA) benefit plan (US) | getHealthReimbursementArrangement(): string | setHealthReimbursementArrangement(string healthReimbursementArrangement): void |
| `hsa` | `string` | Required | Non-cash tax-advantaged medical Health Savings Account (HSA) (US) | getHsa(): string | setHsa(string hsa): void |
| `ira` | `string` | Required | Traditional Invididual Retirement Account (IRA) (US) | getIra(): string | setIra(string ira): void |
| `isa` | `string` | Required | Non-cash Individual Savings Account (ISA) (UK) | getIsa(): string | setIsa(string isa): void |
| `keogh` | `string` | Required | Keogh self-employed retirement plan (US) | getKeogh(): string | setKeogh(string keogh): void |
| `lif` | `string` | Required | Life Income Fund (LIF) retirement account (Canada) | getLif(): string | setLif(string lif): void |
| `lifeInsurance` | `string` | Required | Life insurance account | getLifeInsurance(): string | setLifeInsurance(string lifeInsurance): void |
| `lira` | `string` | Required | Locked-in Retirement Account (LIRA) (Canada) | getLira(): string | setLira(string lira): void |
| `lrif` | `string` | Required | Locked-in Retirement Income Fund (LRIF) (Canada) | getLrif(): string | setLrif(string lrif): void |
| `lrsp` | `string` | Required | Locked-in Retirement Savings Plan (Canada) | getLrsp(): string | setLrsp(string lrsp): void |
| `mutualFund` | `string` | Required | Mutual fund account | getMutualFund(): string | setMutualFund(string mutualFund): void |
| `nonTaxableBrokerageAccount` | `string` | Required | A non-taxable brokerage account that is not covered by a more specific subtype | getNonTaxableBrokerageAccount(): string | setNonTaxableBrokerageAccount(string nonTaxableBrokerageAccount): void |
| `other` | `string` | Required | An account whose type could not be determined | getOther(): string | setOther(string other): void |
| `otherAnnuity` | `string` | Required | An annuity account not covered by other subtypes | getOtherAnnuity(): string | setOtherAnnuity(string otherAnnuity): void |
| `otherInsurance` | `string` | Required | An insurance account not covered by other subtypes | getOtherInsurance(): string | setOtherInsurance(string otherInsurance): void |
| `pension` | `string` | Required | Standard pension account | getPension(): string | setPension(string pension): void |
| `prif` | `string` | Required | Prescribed Registered Retirement Income Fund (Canada) | getPrif(): string | setPrif(string prif): void |
| `profitSharingPlan` | `string` | Required | Plan that gives employees share of company profits | getProfitSharingPlan(): string | setProfitSharingPlan(string profitSharingPlan): void |
| `qshr` | `string` | Required | Qualifying share account | getQshr(): string | setQshr(string qshr): void |
| `rdsp` | `string` | Required | Registered Disability Savings Plan (RSDP) (Canada) | getRdsp(): string | setRdsp(string rdsp): void |
| `resp` | `string` | Required | Registered Education Savings Plan (Canada) | getResp(): string | setResp(string resp): void |
| `retirement` | `string` | Required | Retirement account not covered by other subtypes | getRetirement(): string | setRetirement(string retirement): void |
| `rlif` | `string` | Required | Restricted Life Income Fund (RLIF) (Canada) | getRlif(): string | setRlif(string rlif): void |
| `roth` | `string` | Required | Roth IRA (US) | getRoth(): string | setRoth(string roth): void |
| `roth401K` | `string` | Required | Employer-sponsored Roth 401(k) plan (US) | getRoth401K(): string | setRoth401K(string roth401K): void |
| `rrif` | `string` | Required | Registered Retirement Income Fund (RRIF) (Canada) | getRrif(): string | setRrif(string rrif): void |
| `rrsp` | `string` | Required | Registered Retirement Savings Plan (Canadian, similar to US 401(k)) | getRrsp(): string | setRrsp(string rrsp): void |
| `sarsep` | `string` | Required | Salary Reduction Simplified Employee Pension Plan (SARSEP), discontinued retirement plan (US) | getSarsep(): string | setSarsep(string sarsep): void |
| `sepIra` | `string` | Required | Simplified Employee Pension IRA (SEP IRA), retirement plan for small businesses and self-employed (US) | getSepIra(): string | setSepIra(string sepIra): void |
| `simpleIra` | `string` | Required | Savings Incentive Match Plan for Employees IRA, retirement plan for small businesses (US) | getSimpleIra(): string | setSimpleIra(string simpleIra): void |
| `sipp` | `string` | Required | Self-Invested Personal Pension (SIPP) (UK) | getSipp(): string | setSipp(string sipp): void |
| `stockPlan` | `string` | Required | Standard stock plan account | getStockPlan(): string | setStockPlan(string stockPlan): void |
| `tfsa` | `string` | Required | Tax-Free Savings Account (TFSA), a retirement plan similar to a Roth IRA (Canada) | getTfsa(): string | setTfsa(string tfsa): void |
| `trust` | `string` | Required | Account representing funds or assets held by a trustee for the benefit of a beneficiary. Includes both revocable and irrevocable trusts. | getTrust(): string | setTrust(string trust): void |
| `ugma` | `string` | Required | 'Uniform Gift to Minors Act' (brokerage account for minors, US) | getUgma(): string | setUgma(string ugma): void |
| `utma` | `string` | Required | 'Uniform Transfers to Minors Act' (brokerage account for minors, US) | getUtma(): string | setUtma(string utma): void |
| `variableAnnuity` | `?string` | Optional | Tax-deferred capital accumulation annuity contract | getVariableAnnuity(): ?string | setVariableAnnuity(?string variableAnnuity): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "529a": "529a8",
  "401a": "401a8",
  "401k": "401k4",
  "403b": "403b6",
  "457b": "457b0",
  "brokerage": "brokerage6",
  "cash isa": "cash isa2",
  "education savings account": "education savings account6",
  "fixed annuity": "fixed annuity2",
  "gic": "gic4",
  "health reimbursement arrangement": "health reimbursement arrangement2",
  "hsa": "hsa6",
  "ira": "ira0",
  "isa": "isa8",
  "keogh": "keogh4",
  "lif": "lif4",
  "life insurance": "life insurance2",
  "lira": "lira8",
  "lrif": "lrif4",
  "lrsp": "lrsp8",
  "mutual fund": "mutual fund0",
  "non-taxable brokerage account": "non-taxable brokerage account2",
  "other": "other6",
  "other annuity": "other annuity6",
  "other insurance": "other insurance8",
  "pension": "pension8",
  "prif": "prif8",
  "profit sharing plan": "profit sharing plan8",
  "qshr": "qshr6",
  "rdsp": "rdsp0",
  "resp": "resp2",
  "retirement": "retirement0",
  "rlif": "rlif4",
  "roth": "roth8",
  "roth 401k": "roth 401k2",
  "rrif": "rrif4",
  "rrsp": "rrsp2",
  "sarsep": "sarsep0",
  "sep ira": "sep ira6",
  "simple ira": "simple ira8",
  "sipp": "sipp2",
  "stock plan": "stock plan8",
  "tfsa": "tfsa8",
  "trust": "trust8",
  "ugma": "ugma4",
  "utma": "utma2",
  "variable annuity": "variable annuity2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

