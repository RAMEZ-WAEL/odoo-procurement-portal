# Verification

Everything below was run on 24 December 2026. The module's source is private, so this page lists what was run and what came back.

Environment: Odoo 18.0 Community, Python 3.12, PostgreSQL 16, wkhtmltopdf 0.12.6.1 with patched Qt.

```
odoo-bin -d odoo_test -u employee_workspace --test-tags /employee_workspace --stop-after-init
0 failed, 0 error(s) of 20 tests when loading database 'odoo_test'
```

| Area | What the tests check |
|---|---|
| Approval | Nobody approves their own request, an administrator included. Only an approver can approve. A large amount goes to the board. |
| Quantities | Requested and ordered stay separate through delivery. The order cannot be lower than the request. It locks when approval is requested. |
| Direct access | An employee cannot write a request's state or a bid's amount through the ORM, which is what an API call would do. |
| Sealed bids | No bid before every member has a passphrase. Bids stay sealed until every member enters theirs. A wrong passphrase is refused. A member cannot use someone else's share. A submitted bid cannot be changed. |
| Award | Every signature is needed, and members sign for themselves. |
| Pages | A plain employee is sent away from the stock and tender pages. A storekeeper gets in. A vendor account cannot open the staff portal. An employee cannot open a colleague's request. |

The first run of this suite had two failures, both in "Direct access". That was a real hole and is described in the [README](../README.md#three-bugs).

## Checked in a real browser

* The full request path, one account per role: request, stock check, two quotes, ten ordered for a request of five, approval by a second person, purchase order, receipt, delivery. Stock ended at 7 (2 + 10 − 5).
* The full tender path: three vendors bid from their own accounts, three members unlocked their shares from theirs, all amounts opened together, three signatures, award, purchase order, goods received.
* The five printed tender records and the delivery slip, as PDFs.
* The barcode scan, using a simulated phone camera pointed at a printed label. It recognised the code and opened the delivery form with that product selected.

## Not tested

* Load and large data.
* A real phone camera. The scan was tested with a simulated one.
* An outside security review.
