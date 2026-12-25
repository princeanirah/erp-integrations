# ERP integrations: how the systems talk to each other

How do you find out something broke before your customer calls?

Larkmoor Kitchen Co. makes pots and pans, packs them, and ships them to big retailers. It runs on Dynamics 365, and eight connections carry its orders, its money and its numbers in and out.

## Who noticed first?

On February 23, 2027, a security certificate for one retailer expired. Our EDI provider had warned us, but the email sat in one person's inbox. 126 ship notices waited four hours. The retailer called us.

We fixed it the same day. Then we went back through six months and asked one question about everything that had broken: who noticed first?

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/who-noticed-phone.png">
  <img src="images/who-noticed.png" alt="24 failures in six months. As it happened, we noticed 6 first and somebody else told us about 18. With the alarms, we would notice 22 first.">
</picture>

24 things broke. 18 times, somebody else told us: a retailer, the warehouse, finance, once the CFO.

So we took the same 24 and checked each one against the alarms below. We would have seen 22 of them first, and 18 of them within an hour. Before, it was 5.

## What talks to what

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/what-connects-phone.png">
  <img src="images/what-connects.png" alt="Dynamics 365 F&O and CE in the middle, joined by dual-write. Around them: retailer orders, the bank, sales tax, shipping labels, vendor invoices, payroll and reports. The old website goes off on March 17.">
</picture>

| Connection | How long it can be quiet |
| --- | --- |
| **Retailer orders**<br>EDI | **1 hour**<br>Retailers fine us for late ones. |
| **CE and F&O**<br>Dual-write | **1 hour**<br>A failed record is kept for one day, then it's gone. |
| **Bank**<br>File | **8 a.m.**<br>The bank stops taking payments at 2 p.m. |
| **Sales tax**<br>API | **10 minutes**<br>No tax, no price. Orders stop. |
| **Shipping labels**<br>API | **15 minutes**<br>The truck waits. |
| **Vendor invoices**<br>File | **4 hours**<br>We pay late, or miss a discount. |
| **Payroll**<br>File | **Noon on payday**<br>The close waits. |
| **Reports**<br>File | **7 a.m.**<br>The CFO opens old numbers. |

There was a ninth. It sent a file every night to a website we no longer have. It goes off on March 17.

## Four ways it breaks

| What happens | What we do about it |
| --- | --- |
| **It stopped.**<br>There was an error, in a log nobody reads. | The error goes to a person within 10 minutes. |
| **It went quiet.**<br>No error. The file or the order just never came. | Every connection has a time it should have arrived by. Past that, the alarm rings. |
| **It came in wrong.**<br>It came twice, or the numbers don't match. | We count both sides and compare the totals. |
| **It expired.**<br>A password or a certificate ran out. | One list of every date, and a reminder to two people 60 days ahead. |

The quiet ones are the hardest. Nothing turns red. An order just isn't there.

## The report we read every month

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/the-report-phone.png">
  <img src="images/the-report.png" alt="Power BI report. 24 failures, 18 that somebody else noticed first, and $6,450 in late charges, with the count for each connection as it happened and with the alarms.">
</picture>

The CFO still gets one page a month, with one line about this on it. This is the one the ERP team reads.

## How long did it sit?

<picture>
  <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="images/how-long-phone.gif">
  <img src="images/how-long.gif" alt="Tableau dashboard with a switch. As it happened: 6 of 24 noticed first by us, and many sat for days. With the alarms: 22 of 24, and only two black dots are left.">
</picture>

Each dot is one of the 24. The higher it sits, the longer nobody knew. Turn the alarms on and the black dots drop from 18 to 2.

Those are the two we'd still miss: a sales tax rate that came back as zero, and a vendor's bills read with the wrong date. Everything looked like it worked.

## Click through it yourself

| File | What you can do |
| --- | --- |
| [The Power BI report](connection-failures.pbix)<br>Opens in Power BI Desktop | Pick a connection, or how it broke. The numbers and the list follow. |
| [The Tableau workbook](connection-failures.twbx)<br>Opens in Tableau 2019.2 or newer | Flip the switch, pick a connection, or point at a dot to read what happened. |
| [The list of 24](connection-failures.csv)<br>Opens in Excel | Sort it, or check my math. |

The Power BI and Tableau files need a computer. On a phone, the pictures here show the same numbers.

## What changes, and when

| When | What we do |
| --- | --- |
| **March 12**<br>Make the list | Every connection gets two names: who uses it, and who fixes it. Every password and certificate gets its date. |
| **March 17**<br>The ones that stop the trucks | Alarms on shipping labels and sales tax. The old website's nightly export goes off, because that website is gone. |
| **April 21**<br>The ones that move money | Alarms on the bank, vendor invoices, payroll, and CE and F&O. |
| **May 19**<br>Retailer orders and reports | Retailer orders wait for the new EDI provider, which has to be in by April 30. Until then, the EDI specialist counts both sides by hand, at 10 and at 3. |
| **August 18**<br>The first new one | Project Operations goes live, and what it sends is the first thing to answer our ten questions. |

No new tool to buy. Dynamics, dual-write and our monitoring tool can already send alarms. Nobody had turned them on. It takes 160 hours from our own team and 40 from the Microsoft partner, $10,000, out of project hours already in the budget. In those six months, late documents and late payments cost us $6,450.

## How we'll know it worked

By the end of December:

- We notice first, 9 times out of 10.
- We notice within an hour, 3 times out of 4.
- Nothing expires on us.
- 98.5% of orders and invoices need no hands. In February it was 98.1%.

## If you want the detail

| Page | The question it answers |
|---|---|
| [Before we connect anything new](before-we-connect.md) | Which way should two systems talk, and what has to be answered first? |
| [A new retailer in six weeks](a-new-retailer.md) | How does a new retailer start sending us orders? |
| [What broke, and who noticed](what-broke.md) | What were the 24, who owns each connection, and which ones would we still miss? |
| [The plan on four pages](erp-integrations.pdf) (PDF, best on a computer) | What does it look like, ready to print? |

My other projects cover the pieces around it: [running the ERP all year](https://github.com/princeanirah/erp-operating-plan), [what it costs and who we pay](https://github.com/princeanirah/erp-budget-and-partners), [moving a company onto it](https://github.com/princeanirah/infor-to-dynamics-365), and [proving no data got lost](https://github.com/princeanirah/d365-data-migration-lab).

This is a sample. Larkmoor and the numbers are made up. The process is the real one.

## Who did what

I decide what gets built, I test it, and I stand behind it. AI tools like Claude help me draft scripts and documents. The decisions and the troubleshooting are mine.

Prince Anirah
