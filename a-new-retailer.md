# A new retailer in six weeks

A new retailer wants to send us orders by EDI. One order comes in, and three documents go back: the confirmation, the ship notice and the invoice.

| When | What happens |
| --- | --- |
| **Week 1**<br>Read their rules | Which documents, how fast, and what they charge when one is late.<br>**Done when:** one page lists their deadlines and their fines. |
| **Week 2**<br>Connect | Trade IDs and certificates. Send one test file each way.<br>**Done when:** both sides got the file. |
| **Week 3**<br>Match their numbers to ours | Items, stores, prices, and whether they buy by the piece or by the case.<br>**Done when:** sales signs the list. |
| **Week 4**<br>Test in UAT | An order comes in. The confirmation, ship notice and invoice go back. Then we send a bad one on purpose.<br>**Done when:** they pass all four, and the bad one gets caught. |
| **Week 5**<br>Test the box | Print real labels, pack one pallet, scan it.<br>**Done when:** the warehouse and the retailer both say yes. |
| **Week 6**<br>Go live, by hand | The EDI specialist watches every order.<br>**Done when:** ten orders in a row need no hands. |

After that, the alarms go on and the retailer joins the list.

## What we don't do

- Start one in November or December, or in the week of a close.
- Start two at once.
- Go live because the date came. The ten orders decide.

## What goes wrong most

- **By the piece or by the case.** They order 12 and mean cases. We ship 12 pans.
- **A store we don't know.** They open one, and the first order gets turned away. Ask for the store list every month.
- **The label.** The order was right, the pans were right, and the box still gets turned away. That is why week 5 has its own test.

Back to [ERP integrations](README.md). Larkmoor Kitchen Co. is a made-up company. The process is the real one.
