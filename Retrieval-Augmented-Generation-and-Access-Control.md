A publisher hosts an editorial assistant for two magazines. An editor asks when artwork is due. The answer depends on the magazine, the publication cycle, and which planning documents that editor may read. Retrieval-augmented generation (RAG) gives a model passages retrieved for a question. Lewis and colleagues studied how combining a retriever with a generator can ground answers in an external collection. A service that combines several customers’ collections must also decide whose passages it may retrieve for each request. [Lewis et al., NeurIPS 2020](https://arxiv.org/abs/2005.11401)

## Worked example — rank the eligible documents

Mira edits features for *Harbor*. She may read the Harbor editorial calendar and style guide. Harbor’s contracts are restricted to its business team. The second magazine, *Ridge*, has its own staff. Suppose four documents have the following illustrative relevance scores for Mira’s question.

| Document | Score | Eligible for Mira’s answer? |
| --- | ---: | --- |
| Ridge production calendar | 0.98 | No. It belongs to another tenant. |
| Harbor printing contract | 0.95 | No. Her role lacks permission. |
| Harbor editorial calendar | 0.92 | Yes. The current version lists artwork due on 12 June. |
| Harbor style guide | 0.75 | Yes. It describes the required file format. |

The retrieval service authenticates Mira, obtains her tenant and permissions from a trusted source, and scopes the search accordingly. The model receives only eligible passages. With room for one passage, the editorial calendar wins. Asking a model to omit restricted facts after those facts have already entered its context would leave the service’s disclosure boundary in the wrong place. The service can record the permitted calendar’s version and cite it in the answer.

## Carry permissions through indexing and caching

Splitting a document into chunks creates additional records that need the parent’s access controls. Document titles, snippets, source links, generated answers and support traces can also disclose information. A cache entry for “When is artwork due?” needs a tenant and an authorization context. A reusable answer should carry its source identifiers and versions so the service can recheck permission or invalidate it after a change. Microsoft documents query-time access controls and notes that permission freshness depends on how a particular source synchronizes its metadata. [Microsoft Learn, document-level access control](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)

## Exercise

Mira cached the deadline yesterday. Today she moves to a role that can read only the style guide. The guide contains no due date. What should the assistant return?

**Answer.** Recheck access before serving the cached answer and exclude the calendar. The assistant can offer the permitted file-format guidance and say that the sources available to Mira do not establish a deadline. Even if yesterday’s date is still correct, generating the same answer from yesterday’s access rights would disclose information after the role change.

Related reading · [Causal consistency and session guarantees](https://github.com/onConsensus/website/wiki/Causal-Consistency-and-Session-Guarantees) · [Merkle trees and transparency logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)