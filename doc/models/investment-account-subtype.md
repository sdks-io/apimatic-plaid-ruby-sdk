
# Investment Account Subtype

An investment account. Supported products for `investment` accounts are: Balance and Investments.

*This model accepts additional fields of type Object.*

## Structure

`InvestmentAccountSubtype`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `m_529_a` | `String` | Required | Tax-advantaged college savings and prepaid tuition 529 plans (US) |
| `m_401_a` | `String` | Required | Employer-sponsored money-purchase 401(a) retirement plan (US) |
| `m_401_k` | `String` | Required | Standard 401(k) retirement account (US) |
| `m_403_b` | `String` | Required | 403(b) retirement savings account for non-profits and schools (US) |
| `m_457_b` | `String` | Required | Tax-advantaged deferred-compensation 457(b) retirement plan for governments and non-profits (US) |
| `brokerage` | `String` | Required | Standard brokerage account |
| `cash_isa` | `String` | Required | Individual Savings Account (ISA) that pays interest tax-free (UK) |
| `education_savings_account` | `String` | Required | Tax-advantaged Coverdell Education Savings Account (ESA) (US) |
| `fixed_annuity` | `String` | Required | Fixed annuity |
| `gic` | `String` | Required | Guaranteed Investment Certificate (Canada) |
| `health_reimbursement_arrangement` | `String` | Required | Tax-advantaged Health Reimbursement Arrangement (HRA) benefit plan (US) |
| `hsa` | `String` | Required | Non-cash tax-advantaged medical Health Savings Account (HSA) (US) |
| `ira` | `String` | Required | Traditional Invididual Retirement Account (IRA) (US) |
| `isa` | `String` | Required | Non-cash Individual Savings Account (ISA) (UK) |
| `keogh` | `String` | Required | Keogh self-employed retirement plan (US) |
| `lif` | `String` | Required | Life Income Fund (LIF) retirement account (Canada) |
| `life_insurance` | `String` | Required | Life insurance account |
| `lira` | `String` | Required | Locked-in Retirement Account (LIRA) (Canada) |
| `lrif` | `String` | Required | Locked-in Retirement Income Fund (LRIF) (Canada) |
| `lrsp` | `String` | Required | Locked-in Retirement Savings Plan (Canada) |
| `mutual_fund` | `String` | Required | Mutual fund account |
| `non_taxable_brokerage_account` | `String` | Required | A non-taxable brokerage account that is not covered by a more specific subtype |
| `other` | `String` | Required | An account whose type could not be determined |
| `other_annuity` | `String` | Required | An annuity account not covered by other subtypes |
| `other_insurance` | `String` | Required | An insurance account not covered by other subtypes |
| `pension` | `String` | Required | Standard pension account |
| `prif` | `String` | Required | Prescribed Registered Retirement Income Fund (Canada) |
| `profit_sharing_plan` | `String` | Required | Plan that gives employees share of company profits |
| `qshr` | `String` | Required | Qualifying share account |
| `rdsp` | `String` | Required | Registered Disability Savings Plan (RSDP) (Canada) |
| `resp` | `String` | Required | Registered Education Savings Plan (Canada) |
| `retirement` | `String` | Required | Retirement account not covered by other subtypes |
| `rlif` | `String` | Required | Restricted Life Income Fund (RLIF) (Canada) |
| `roth` | `String` | Required | Roth IRA (US) |
| `roth_401_k` | `String` | Required | Employer-sponsored Roth 401(k) plan (US) |
| `rrif` | `String` | Required | Registered Retirement Income Fund (RRIF) (Canada) |
| `rrsp` | `String` | Required | Registered Retirement Savings Plan (Canadian, similar to US 401(k)) |
| `sarsep` | `String` | Required | Salary Reduction Simplified Employee Pension Plan (SARSEP), discontinued retirement plan (US) |
| `sep_ira` | `String` | Required | Simplified Employee Pension IRA (SEP IRA), retirement plan for small businesses and self-employed (US) |
| `simple_ira` | `String` | Required | Savings Incentive Match Plan for Employees IRA, retirement plan for small businesses (US) |
| `sipp` | `String` | Required | Self-Invested Personal Pension (SIPP) (UK) |
| `stock_plan` | `String` | Required | Standard stock plan account |
| `tfsa` | `String` | Required | Tax-Free Savings Account (TFSA), a retirement plan similar to a Roth IRA (Canada) |
| `trust` | `String` | Required | Account representing funds or assets held by a trustee for the benefit of a beneficiary. Includes both revocable and irrevocable trusts. |
| `ugma` | `String` | Required | 'Uniform Gift to Minors Act' (brokerage account for minors, US) |
| `utma` | `String` | Required | 'Uniform Transfers to Minors Act' (brokerage account for minors, US) |
| `variable_annuity` | `String` | Optional | Tax-deferred capital accumulation annuity contract |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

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

