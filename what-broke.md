# What broke, and who noticed

Six months, from September 2026 to February 2027. 24 failures.

- [Who owns each connection](#who-owns-each-connection)
- [The two we would still miss](#the-two-we-would-still-miss)
- [All 24](#all-24)
- [Every morning at 7](#every-morning-at-7)
- [Doesn't the EDI provider warn you?](#doesnt-the-edi-provider-warn-you)
- [Certificates got shorter](#certificates-got-shorter)

## Who owns each connection

Two names on every line. One uses it, and one fixes it.

| Connection | Who |
| --- | --- |
| **Retailer orders**<br>Orders come in. The confirmation, ship notice and invoice go back. | Customer service lead uses it<br>EDI specialist fixes it |
| **CE and F&O**<br>Customers, orders and cases, both ways. | Regional sales manager uses it<br>Developers fix it |
| **Bank**<br>Payments go out. Statements come in every morning. | Finance controller uses it<br>ERP administrator fixes it |
| **Sales tax**<br>The tax on every order and invoice. | Finance systems analyst uses it<br>Developers fix it |
| **Shipping labels**<br>Labels and packing slips, while the order is packed. | Warehouse lead uses it<br>ERP administrator fixes it |
| **Vendor invoices**<br>Bills from our vendors, read and loaded. | Accounts payable lead uses it<br>ERP administrator fixes it |
| **Payroll**<br>One journal, every payday. | Finance systems analyst uses it<br>ERP administrator fixes it |
| **Reports**<br>A copy of the day's numbers, every night. | Finance controller uses it<br>ERP administrator fixes it |

## The two we would still miss

In both, everything arrived and the counts matched, but a number was wrong. A person has to catch those, so finance checks tax by state every week, and accounts payable checks the dates on a few bills.

## All 24

The time is how long it sat before anyone noticed.

| What broke | Who noticed first |
| --- | --- |
| **Sep 3, Reports**<br>The nightly copy stopped halfway, so sales looked low. | **Finance**, 7 hours<br>With the alarm: 5 hours |
| **Sep 14, Retailer orders**<br>A weekend change turned off the job that sends confirmations. | **A retailer**, 33 hours<br>With the alarm: 7 hours |
| **Sep 14, Shipping labels**<br>The same change broke the label login. Nothing printed. | **Warehouse**, 30 minutes<br>With the alarm: 10 minutes |
| **Sep 22, Retailer orders**<br>A retailer changed an item number, and its orders were turned away. | **Customer service**, 28 hours<br>With the alarm: 10 minutes |
| **Oct 6, CE and F&O**<br>A required field was blank. New customers never crossed over. | **Sales**, 45 hours<br>With the alarm: 10 minutes |
| **Oct 14, Bank**<br>The morning statement never came. | **Finance**, 4 hours<br>With the alarm: 1 hour |
| **Oct 20, Sales tax**<br>The tax service was down, so orders had no price. | **ERP team**, 15 minutes<br>With the alarm: 10 minutes |
| **Oct 29, Retailer orders**<br>Invoices went out by the piece instead of by the case. | **A retailer**, 4 days<br>With the alarm: 1 hour |
| **Nov 5, Retailer orders**<br>One bad ship notice held up the ones behind it. | **ERP team**, 2 hours<br>With the alarm: 10 minutes |
| **Nov 10, Vendor invoices**<br>Scanned bills stopped loading. | **Accounts payable**, 2 days<br>With the alarm: 4 hours |
| **Nov 18, Shipping labels**<br>The label company moved to a new web address. | **Warehouse**, 25 minutes<br>With the alarm: 10 minutes |
| **Nov 30, Retailer orders**<br>One retailer's orders came in twice. | **Warehouse**, 3 hours<br>With the alarm: 1 hour |
| **Dec 3, CE and F&O**<br>Two people changed the same customer at once. | **ERP team**, 3 hours<br>With the alarm: 10 minutes |
| **Dec 8, Retailer orders**<br>The password to one retailer's mailbox ran out. | **Customer service**, 6 hours<br>It wouldn't have happened |
| **Dec 16, Bank**<br>The bank turned down a payment file. Its note sat in a folder. | **A vendor**, 2 days<br>With the alarm: 10 minutes |
| **Dec 22, Reports**<br>The nightly copy didn't run. The report showed old numbers. | **The CFO**, 6 hours<br>With the alarm: 5 hours |
| **Jan 6, CE and F&O**<br>New ship-to addresses never crossed over. | **Sales**, 29 hours<br>With the alarm: 1 hour |
| **Jan 12, Retailer orders**<br>A new store wasn't on our list, so its orders were turned away. | **ERP team**, 20 minutes<br>With the alarm: 10 minutes |
| **Jan 19, Sales tax**<br>Tax came back as zero for one state. | **Finance**, 8 days<br>We would still miss it |
| **Jan 26, Bank**<br>The same statement came twice. | **ERP team**, 1 hour<br>With the alarm: 1 hour |
| **Feb 4, CE and F&O**<br>A product name was too long for the other side. | **ERP team**, 3 hours<br>With the alarm: 10 minutes |
| **Feb 16, Vendor invoices**<br>One vendor's bills were read with the wrong date. | **Accounts payable**, 3 days<br>We would still miss it |
| **Feb 23, Retailer orders**<br>One retailer's security certificate expired. | **A retailer**, 3 hours<br>It wouldn't have happened |
| **Feb 25, Shipping labels**<br>Packing slips printed, but no labels came with them. | **Warehouse**, 35 minutes<br>With the alarm: 15 minutes |

The same list, with times, counts and charges, is in [connection-failures.csv](connection-failures.csv).

## Every morning at 7

The ERP administrator opens one page and answers four questions. It takes five minutes.

1. Did everything come that should have?
2. Do the counts match on both sides?
3. Is anything waiting?
4. What expires in the next 60 days?

At night, an alarm waits for the 7 a.m. check, unless it stops the trucks or the close. Then it wakes someone up. What happens next follows the same rules as [any other problem](https://github.com/princeanirah/erp-operating-plan/blob/main/roadmap-support-90-days.md#when-it-breaks).

Every three months we break one on purpose in UAT, to see if the alarm rings.

## Doesn't the EDI provider warn you?

A good one does. It gives you the date and tells you what it needs from you. Some leave it to you.

On February 23 the warning came, but only one person got it. So now every date goes on our own list, and the reminder goes to both names on the line. We also ask about it before we sign with a provider.

## Certificates got shorter

Until March 2026, a public certificate could last more than a year. Now it is 200 days, and from March 15, 2027, it is 100. What used to run out once a year will run out about four times. A reminder in someone's calendar can't keep up with that, so those renew by themselves, and the alarm tells us if one didn't. Certificates we trade directly with a retailer follow that retailer's dates.

## Where the rules come from

- [Dual-write errors and alerts](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/data-entities/dual-write/errors-and-alerts)
- [How systems connect to Dynamics 365 finance and operations apps](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/data-entities/integration-overview)
- [Business events](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/home-page)
- [Certificate rules, section 6.3.2](https://github.com/cabforum/servercert/blob/main/docs/BR.md)

Back to [ERP integrations](README.md). Larkmoor Kitchen Co. is a made-up company. The process is the real one.
