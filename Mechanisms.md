# Mechanisms

Each page in this section states one planning mechanism that ships with demplan, precisely enough
to reimplement it: who the participants are, the model each of them solves, the closed-form or
numerical solution they follow, the rule that adjusts prices or other signals between rounds, and
the stopping rule. Every page gives its notation, the mapping from symbols to the fields of an
`Economy` and a `Plan`, the parameters of a published data set, and its sources.

How to run a mechanism is in the [Reference](Reference-Index) pages; this section states what the
mechanism computes.

| Mechanism | Implementation | Page |
|---|---|---|
| Hahnel (2021) participatory annual planning: worker and consumer councils with Cobb-Douglas technology and utility, a facilitation board adjusting indicative prices | `demplan.prefabs.hahnel.HahnelBook2021` | [Hahnel (2021)](Mechanism-Hahnel-2021) |

A new mechanism added to the library gets its own page here, in the same structure.
