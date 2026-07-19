# Product brief

_Working document · July 19, 2026_

## The idea

Most Americans encounter a long list of unfamiliar names when they vote. The
information gap is worst in local elections, even though local officials often
make decisions with immediate effects on schools, policing, housing, courts,
utilities, and public spending.

Digpan is a neutral political education website with a profile for every active
legislator, officeholder, and filed candidate in its coverage universe. It
collects public records, candidate statements, legislative behavior, funding,
relationships, and other evidence into a form normal people can actually use.

People can inspect a race, compare candidates, and see where they align or
disagree. Digpan does not endorse candidates and does not decide which issues a
voter should value.

## Goal

Make it possible for a voter to understand every meaningful choice on their
ballot with the same confidence and ease they currently reserve for the most
famous national races.

The ideal experience answers five questions:

1. Who is actually on my ballot?
2. What power does this office have?
3. What has each candidate said and done?
4. Where do the candidates and I align or disagree?
5. What is the evidence, and where is it incomplete or contested?

## Product thesis

Existing civic products usually optimize for one of four things: ballot lookup,
encyclopedic coverage, issue matching, or political accountability data. Digpan
can combine them while treating interface quality as part of the substance.

Taste is not decoration. In a product people approach with anxiety and limited
time, hierarchy, typography, pacing, language, and interaction design determine
whether the evidence is understood at all. Digpan should feel calm, exact,
curious, and alive—not like a government portal, an NGO pamphlet, a campaign
mailer, or an SEO content farm.

The product should be:

- **Beautiful enough to invite exploration.** Profiles should feel authored and
  composed even when the underlying research is machine-assisted.
- **Fast enough for the week before an election.** A voter should get oriented
  in seconds and go deeper without losing context.
- **Dense without being cluttered.** Progressive disclosure should keep the
  first screen legible while preserving the underlying record.
- **Opinionated about evidence, not outcomes.** Digpan can enforce strong rules
  about provenance without enforcing political conclusions.
- **Specific to the office.** A school-board candidate should not be scored on
  foreign policy; a senator should not be compared on municipal trash pickup.

## The core object: an evidence-backed claim

A politician profile should not be one generated biography. It should be a
view over small, inspectable claims:

```yaml
person: Jane Doe
office: Texas House District 00
issue: school vouchers
position: supports
evidence_type: direct_statement
source_url: https://example.org/source
published_at: 2026-05-14
observed_at: 2026-05-16
confidence: high
scope: state-funded education savings accounts
contradictory_evidence: []
```

The interface can summarize those claims, but the claims and their provenance
remain the source of truth.

## What AI changes

Agents can make exhaustive research far more feasible by discovering candidate
pages, monitoring changes, extracting claims, joining identities across public
datasets, checking citations, and escalating contradictions.

AI does not make the result unbiased. It scales whatever source hierarchy,
taxonomy, and editorial rules it is given. Digpan therefore uses AI for research
and presentation inside an auditable system; it does not treat model output as
self-authenticating truth.

Embeddings are useful for discovery, retrieval, clustering, and duplicate
detection. They should not be the hidden basis of a voter-facing alignment
score. Matching should use explicit dimensions, user-controlled weights, and a
plain-language explanation of the result.

## Initial scope

“Every political actor” is not a finite category. The first defensible universe
is:

1. Current elected officeholders.
2. Candidates officially filed for covered elections.
3. Committees, donors, endorsers, and organizations directly connected to those
   people.
4. Historical people and records needed to explain the current field.

The best pilot is not Congress, where data is abundant and competition is
strong. It is one upcoming election in a Texas metro area, covering every race
on the ballot—including judges, county offices, school boards, and obscure
contests. That tests the actual differentiator: depth, local completeness, and
interface quality at once.

## Privacy promise

The name makes privacy an especially important product constraint. Digpan
watches institutions; it must not build dossiers on voters.

- No account should be required for the core experience.
- Address lookup should retain the minimum data possible.
- Political answers and alignment calculations should run locally when
  practical.
- Voter preferences should not be sold, shared, or used for ad targeting.
- Scoring logic and data provenance should be inspectable.
- “Delete my data” should be simple, complete, and unsurprising.

## Not the product

Digpan is not a campaign, an endorsement engine, a horse-race news site, a
social network for political fighting, or a chatbot that invents a confident
answer to “who should I vote for?”

