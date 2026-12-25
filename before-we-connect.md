# Before we connect anything new

Somebody wants two systems to talk. We answer two things before anyone builds it: which way, and ten questions.

## Which way should they talk?

| When | Use this |
| --- | --- |
| **Someone is waiting for the answer** | **API**<br>One system asks, and the other answers right then. Sales tax and labels work this way. |
| **The same record lives in CE and F&O** | **Dual-write**<br>It comes with Dynamics. A change on one side shows up on the other in seconds. |
| **A lot at once, on a schedule** | **File**<br>The system picks it up and loads it. Nobody saves it to a desktop. Bank, payroll and vendor invoices. |
| **A retailer sends everyone the same documents** | **EDI**<br>Their rules, their format. We match it. |
| **Another system needs to know it happened** | **Business event**<br>Dynamics sends a short message, like "this order shipped," and moves on. |

If two of them would work, take the simpler one. When nobody is waiting for the answer, a file is easier to fix than an API.

[Microsoft's advice](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/data-entities/integration-overview) is to use its batch import once you pass a few hundred thousand records.

## Ten questions

If one of these has no answer, it doesn't go live. Here they are for the payroll file, which started on February 17.

| The question | Our answer for payroll |
| --- | --- |
| **1. Who needs it, and what stops without it?** | Finance. The close waits. |
| **2. How fast does it have to be?** | Once a payday, by noon. |
| **3. Which system is right when they disagree?** | Payroll. |
| **4. Who owns it on each side?** | The finance systems analyst uses it. The ERP administrator fixes it. The payroll company has a support line. |
| **5. How do we know it didn't come?** | The alarm rings at noon on payday. |
| **6. How do we know it came in wrong?** | The journal total has to match payroll's, to the cent. |
| **7. What if it comes twice?** | The second one is turned away. Each file carries its pay date. |
| **8. What can expire?** | One password. It's on the list, with its date. |
| **9. What can it see?** | The payroll journal, and nothing else. It has its own login, never a person's. |
| **10. How do we turn it off?** | One switch. Finance types the journal in, the way they did before. |

The person who needs it, the person who fixes it, and the security analyst all say yes. Then it goes live on a [normal code night](https://github.com/princeanirah/erp-operating-plan/blob/main/how-the-plan-works.md).

August 18 is the first new one to go through it, with Project Operations.

## Where people get this wrong

- **They connect it with someone's own login.** That person leaves, and it stops.
- **They test the good file.** Send it a bad one, and send the good one twice.
- **They count what arrived.** Count what should have arrived.

Back to [ERP integrations](README.md). Larkmoor Kitchen Co. is a made-up company. The process is the real one.
