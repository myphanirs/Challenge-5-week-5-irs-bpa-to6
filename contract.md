# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

One return is sent as `dataframe_split`: `columns` holds these twelve fields, in this order, and `data` holds one row of their values in the same order. All twelve are required (each is a number, type double):

1. `filing_status`
2. `wages_amt`
3. `taxable_interest_amt`
4. `other_income_amt`
5. `total_income`
6. `agi_amt`
7. `deduction_amt`
8. `deduction_missing`
9. `total_tax_amt`
10. `withholding_amt`
11. `tax_to_agi`
12. `deduction_to_agi`

The call sends the token as `Authorization: Bearer <token>`, read from the secret, and waits at most 30 seconds (`TIMEOUT_SECONDS`).

## Back on success

Status code 200. The score is the first value in the response's `predictions` list (`predictions[0]`): `yes` or `no`, a relative risk indicator for the case. `get_score` returns that value.

## Back on failure

`get_score` returns "no score now" (`NO_SCORE`) in every failure case, and never hangs or raises an error:

- Refused call: status code 401 or 403 (the token is missing, wrong or not allowed).
- Bad request: status code 400 (for example, a required field is left out), or any other status code that is not 200.
- No answer in time: no status code; the call times out after 30 seconds.
