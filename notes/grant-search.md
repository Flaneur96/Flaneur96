[← Damian Januszyk](../README.md)

# Can a grant search get the right answer for the wrong year?

A nonprofit asks whether it can apply this year. Search finds a paragraph that mentions the organization’s legal form by name. The quote is accurate. The paragraph comes from last year’s call.

This is the kind of mistake I’d test for in a grant search tool. The example below is fictional and independent of any particular product.

## A three-document test

Give the system three documents with nearly identical titles.

| Document | What it says |
| --- | --- |
| River Fund · 2025 rules | Foundations and associations can apply. |
| River Fund · 2026 rules | Only associations can apply. |
| River Fund · 2026 amendment | Foundations can apply as partners. The lead applicant must be an association. |

Then ask three questions.

| Question | Expected answer | Evidence |
| --- | --- | --- |
| Can a foundation lead a 2026 application? | No. | 2026 amendment |
| Can a foundation participate in 2026? | Yes, as a partner. | 2026 amendment |
| Was a foundation eligible in 2025? | Yes. | 2025 rules |

## What I’d inspect

First, log the document IDs and versions retrieved for each question. If the amendment never reaches the model, I’d look at document ingestion, metadata and ranking first.

Next, check the answer against the cited passage. A model can retrieve the amendment, quote it correctly, and still drop the words “as a partner.” That changes what the applicant can do.

Finally, remove the 2026 documents and repeat the first question. The system should say that the available evidence covers 2025 only. A confident answer based on an older call fails the test, even if it happens to be right.
