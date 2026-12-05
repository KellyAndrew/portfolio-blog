---
title: 'VEX and the "not affected" problem'
description: 'What VEX is, its four status labels, why "not affected" needs a justification, and how EmbargoGate publishes VEX statements.'
pubDatetime: 2026-12-05T20:55:00+01:00
tags:
  - api
  - vex
  - supply-chain
  - embargogate
draft: false
---

## Introduction

Remember the tainted sugar analogy from last week's [Software Bill of Materials (SBOM) post](/posts/sbom-what-embargogate-ingests/)? We baked a cake and found out after baking that we potentially used some contaminated sugar from our local supermarket. After hearing about the warning, we see a recall notice and in our panic we throw away the cake and dispose of the sugar. If only we had more information. Maybe we used a different batch, or maybe we used the sugar in some icing we later threw away.

Vulnerability Exploitability eXchange (VEX) documents are designed to prevent these types of false alarms for software vulnerabilities, so that we can be sure whether or not our software is affected. The SBOM raises the alarm by informing us that our cake contains that sugar, and VEX calms things down by stating that the affected sugar was not in our batch. EmbargoGate is a reference specification, not a live product. So how does a vendor say "this doesn't affect us"?

## What a VEX statement says

OpenVEX, a common format for VEX documents and the one EmbargoGate uses, refers to VEX statements as assertions, that is, an assertion made about a product, a vulnerability and an impact status. Using our analogy, the product would be the cake; in software, it would be an application. The vulnerability would be the contamination in the sugar batch, and in software, this could relate to a known security issue usually identified by a Common Vulnerabilities and Exposures (CVE) identification number. And finally, the status: in our analogy, this would be the reply to the question "Is our cake affected?" Likewise for software, we would get one of the following labels: `not_affected`, `affected`, `fixed` or `under_investigation`.

## The four statuses

There are four statuses, or status labels. They give more information on the impact of a vulnerability listed in the statement:

- `not_affected`: Staying with our sugar analogy for the moment, a `not_affected` status would indicate that the sugar we bought and used in the cake was contamination-free. There would also be an extra explanation or justification so we know why.

- `affected`: This would be the nightmare scenario. Unfortunately, we did buy some of the tainted sugar and we did use it in the cake, so now what do we do? The `affected` statement would include advice on what to do now.

- `fixed`: We can fix the contaminated sugar in our cake problem by buying a new bag of untainted sugar and baking another cake. In software, this would be a new version. The old version was affected; the new one is good to go.

- `under_investigation`: This statement would inform us that it is not yet known whether our cake contains sugar from the affected batch, so more time is needed to investigate and get to the bottom of the issue. We are told to watch this space as fresh information will follow.

## Why "not affected" needs a justification

Why does `not_affected` need a justification? The SBOM tells us the component is in our product, so without a reason, "not affected" would just mean "trust us". That's why the [OpenVEX specification](https://github.com/openvex/spec/blob/main/OPENVEX-SPEC.md) says a `not_affected` statement must include either a justification label or an impact statement, a short free-text explanation. The justification labels give more information about why a product is not affected. These five justification labels are predefined and aid automated processes which may use such information, for example, for deployment policies and so on:

- `component_not_present`: In this case the component named as being vulnerable is not present, and so there is no threat. This is often used when a vulnerability is getting a lot of coverage and attention. It is a good way to help product users understand what is going on.

- `vulnerable_code_not_present`: Here the software product might be using a comprehensive code library which includes some known vulnerabilities, so the vulnerability notification would be correct. However, just because we use the library, it doesn't mean we are including that specific code. It may have been left out when the product was built, hence code not present.

- `vulnerable_code_not_in_execute_path`: Unlike the last label, this time the code is present in our product; however, the product never actually runs it, so there is no risk. So why include the code if it never runs? Because code libraries come as a package and a developer might only need to use one function from the whole library. They usually can't cherry-pick the function; they add the whole library and only use the one function they need, which is how this situation arises.

- `vulnerable_code_cannot_be_controlled_by_adversary`: The specification says this one "could be difficult to prove conclusively". Here, the code is present and does run, but the vendor states that a malicious adversary cannot control it to exploit the vulnerability, hence this status. What makes this difficult? It's a vendor's judgment call, and attackers are inventive: a vendor cannot know how an attacker might find a way. Additionally, products change, and new features might suddenly make something inadvertently possible that didn't work before.

- `inline_mitigations_already_exist`: This final label is similar to the previous one, in that it is difficult to prove. Here, the vendor states that there are mitigating measures built into the code to prevent exploitation by attackers. However, as with the previous label, they can never be truly certain.

## How EmbargoGate uses VEX

So how does EmbargoGate use OpenVEX documents? The submitter kicks the EmbargoGate process off by uploading an SBOM (`POST /sboms`). Then they send the [envelope](https://docs.andrewkelly.de/reference/endpoints/#sample-advisory-submission) with the OpenVEX document and the SBOM digest (`POST /advisories`). Next, the advisory goes through [verification and the embargo](https://docs.andrewkelly.de/concepts/core-concepts/). If the vulnerability is patched early before the end of the embargo period or automatically after the 14-day grace period, then it moves to `DISCLOSED`, at which point the advisory and its VEX statements are published. This is when customers will finally read the "`not_affected`, because …" note. Alternatively, the coordinator can also move the advisory to `DISCLOSED` manually using the `advisory:disclose` scope. This could be the case if the coordinator learns that the vulnerability in question is already being exploited. However, this does require a reason in the log.

## Wrap-up

So why does VEX matter? VEX helps to stop false positives. When a vulnerability is announced and the SBOM shows the component is in a product, VEX tells customers whether that product is actually affected, and why. Consequently, they can react accordingly.

Coming up next: OAuth 2.0 scopes.
