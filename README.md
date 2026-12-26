# Odoo Procurement Portal

A purchasing and tender portal inside Odoo 18: an employee asks for something, the right person approves it, stock moves, and no single person can open a sealed bid.

![Demo: a vendor submits a sealed bid, and it stays closed until the third committee member enters a passphrase](docs/demo.gif)

**[Watch the full 84-second demo (MP4)](docs/demo.mp4):** request, quotes, approval, purchase order, delivery, then a sealed-bid tender.

> This is a case study, and there is no source code in this repository. The module is private, and I can open it and walk you through it in an interview. The company, people, vendors and prices in the pictures are all invented.

## The problem

When purchasing runs on paper forms and e-mail, simple questions get hard to answer. Who approved this? Did we already have five of these in the store room? Why did we order ten when somebody asked for five?

Tenders add a harder one: how does a vendor know that nobody looked at their price before the opening?

The portal puts the whole path on top of Odoo's own stock and purchase apps, so a request ends as a real purchase order, a real receipt and a real delivery.

| The storekeeper's dashboard | Quotes, priced per item |
|---|---|
| ![Requests, receipts, deliveries and low stock on one dashboard](docs/media/05-dashboard.png) | ![Two vendor quotes compared per item](docs/media/02-quotes.png) |

| Approval by a second person | Delivered, with five kept in stock |
|---|---|
| ![An approver sees the quotes and the total](docs/media/03-approval.png) | ![Five delivered to the requester, five kept in stock](docs/media/04-delivered.png) |

## How it works

### A purchase request

```mermaid
flowchart TD
    A[Employee<br/>asks for items] --> B{In stock?}
    B -- yes --> H[Deliver<br/>and complete]
    B -- no --> C[Storekeeper<br/>collects quotes]
    C --> D{Total above<br/>the limit?}
    D -- no --> E[Director approves]
    D -- yes --> F[Board approves]
    E --> G[Purchase order<br/>and receipt]
    F --> G
    G --> H
```

### A tender

1. The storekeeper publishes the tender and seats at least three committee members.
2. Each member sets their own passphrase. Bidding stays closed until all of them have.
3. Vendors send their bids from their own accounts. Each amount is encrypted before it is saved.
4. Bidding closes. The list shows who sent a bid, and no amounts.
5. Every member enters their passphrase. When the last one is in, all bids open together.
6. The committee picks a winner, each member signs, and the award becomes a purchase order.

### Who uses it

There are four staff roles (employee, storekeeper, approver, committee member) and a separate portal where vendors see only the tenders they bought documents for. The interface is in English and Turkish, has a dark mode, and works on a phone, where the camera reads a product's barcode and opens the delivery form.

| Dashboard on a phone | After scanning a label | The printed decision |
|---|---|---|
| <img src="docs/media/09-phone-dashboard.png" width="240" alt="Dashboard on a phone"> | <img src="docs/media/10-phone-after-scan.png" width="240" alt="Delivery form with the scanned product already chosen"> | <img src="docs/media/11-printed-decision.png" width="330" alt="Tender decision printed as a PDF"> |

### Data model

```mermaid
erDiagram
    REQUEST ||--|{ REQUEST_LINE : "asks for"
    REQUEST ||--o{ QUOTE : "compares"
    QUOTE ||--|{ QUOTE_LINE : "prices"
    REQUEST_LINE ||--o{ QUOTE_LINE : "is priced in"
    REQUEST |o--o| PURCHASE_ORDER : "becomes"
    TENDER ||--|{ TENDER_LINE : "asks for"
    TENDER ||--o{ BID : "receives"
    TENDER ||--o{ DOCUMENT_BUYER : "sells documents to"
    TENDER ||--|{ COMMITTEE_MEMBER : "is decided by"
    TENDER ||--|{ KEY_SHARE : "is locked by"
    TENDER |o--o| PURCHASE_ORDER : " "
```

`PURCHASE_ORDER`, receipts and deliveries are Odoo's own records. The rest are the module's.

<details>
<summary>More screens</summary>

| Asking for something | A vendor's bid form |
|---|---|
| ![Request form](docs/media/01-new-request.png) | ![Bid form with the encryption note](docs/media/06-vendor-bid.png) |

</details>

## Three decisions

### 1. A key that nobody holds

**Problem.** "Only the committee can see the bids" usually means a permission flag, and an administrator can change a flag.

**Choice.** Each tender has its own RSA key pair. A bid is encrypted with the public key before it is saved. The private key is encrypted with a key that is never stored: it is split into one random share per committee member, and each share is locked with that member's passphrase. Two out of three members get nothing, and the same goes for someone who only copies the database.

**Trade-off.** If one member forgets the passphrase, the bids are lost and the tender has to be repeated. A "two out of three" scheme would be kinder, but then two people could open the bids without the third.

| Two of three members are in | All three are in |
|---|---|
| ![Every amount still says Sealed](docs/media/07-bids-sealed.png) | ![All amounts open together](docs/media/08-bids-opened.png) |

### 2. Nobody approves their own request, including an administrator

**Problem.** Hiding the Approve button does not stop anyone from sending the form by hand.

**Choice.** The rule sits in the model, not in the page. Approving and rejecting both go through the same check, which compares the person who is deciding with the person who asked, and refuses if they are the same.

**Trade-off.** A one-person office cannot use the approval step at all. I kept the rule without exceptions, because an approval you give yourself proves nothing.

### 3. What was requested and what was ordered are two numbers

**Problem.** In the first version they were one field. In a test, somebody asked for 1 item, 100 were bought, and the system handed all 100 to that person.

**Choice.** The requested quantity never changes and is what gets delivered. The ordered quantity can be higher, and the difference stays in stock. Both lock when the request goes for approval, because the approver agreed to a specific amount.

**Trade-off.** The storekeeper sees one more column and has to understand it, so the screen says it in words: "+5 to stock".

## Five bugs

**Vendors could open the staff dashboard.** While testing the vendor portal I logged in as a vendor and typed the staff address. It opened. The check only asked "is this user logged in?", and a vendor is. The guard now runs before every staff page and refuses external accounts. A test opens the page as a vendor and expects the refusal.

**Employees could skip the workflow.** The screens enforced every rule, but the access list still gave ordinary employees write permission on the tables behind them. A direct API call could set a request to `approved` or fill in a bid amount. The automated tests caught this one: two of them failed on their first run. Employees now have no direct access to those tables, and every change goes through the checked methods.

**PDF headers disappeared, twice.** The first time, the server had the distribution's `wkhtmltopdf`, which ignores Odoo's header and footer files without an error. The patched build fixed it. Weeks later they were gone again: Odoo rewrites its base address when an administrator logs in, I had logged in from a phone, and the PDF tool could no longer reach the header. Freezing that setting (`web.base.url.freeze`) ended it.

**A failed step was half saved.** The pages catch an error and show it as a message, so Odoo saw a request that had worked and saved whatever the step had done up to that point. A vendor who typed a letter instead of a price got an error, and left an empty envelope in the register that could never be opened, which blocked the whole tender. Every step now runs inside a database savepoint: it happens completely or not at all.

**Goods could be handed over twice.** The step that delivers from stock checked whether the items were there, but not whether it had already run. Sending the form again delivered again. The step now checks the request's state, and eight people pressing the button in the same moment move the stock once.

## How it was checked

* 54 tests run inside Odoo 18 with PostgreSQL. They cover self-approval, roles, the two quantities, direct writes, vendor access, the sealed bids, half-finished steps and the deadline.
* The same button pressed by eight sessions at once, and three vendors bidding in the same moment, on a running server.
* 1,800 form submissions with hostile values. No crash, and nothing half saved.
* The demo video is one real run through the browser with six staff accounts and three vendor accounts. Waiting time and repeated steps are cut out.

Commands and results are in [docs/VERIFICATION.md](docs/VERIFICATION.md).

## Known limitations

* The server has to be trusted at three moments: while the committee sets its passphrases, when a bid arrives, and during the opening session. Someone who can read its database or change its code at those moments could learn the key or an amount. Encrypting in each person's browser would close that gap.
* Online bids stop at the deadline by themselves, but closing the register is a manual step.
* An inventory manager or administrator can still edit records in Odoo's back office, outside the portal.
* It has no load tests, so I make no claim about large data.

## My role

The project began as a university assignment and continued as my personal project. It has run on a test installation only and was never used in operation.

I decided what the workflow should do, tested it in the browser with a separate account for each role, and set up and ran the Linux server, the database and the deployments for my test installation. The private repository has 61 commits from July to September 2026, 58 of them mine.

## Copyright

Copyright (c) 2026 Ramez Wael. All rights reserved for the text, images and video in this repository. They are published for viewing only. The source code of the module is private, is not part of this repository and has its own licence.
