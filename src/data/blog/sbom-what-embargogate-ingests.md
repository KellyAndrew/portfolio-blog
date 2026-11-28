---
title: "What is an SBOM, and what does EmbargoGate ingest?"
description: "What a software bill of materials (SBOM) contains, how EmbargoGate ingests one, and why it parses SBOMs in a sandbox."
pubDatetime: 2026-11-28T22:20:00+01:00
tags:
  - api
  - sbom
  - supply-chain
  - embargogate
draft: false
---

## Introduction

A product manager asks me what a Software Bill of Materials (SBOM) is and why EmbargoGate API needs it. In a nutshell, an SBOM is like a shopping list of ingredients. Let's say to bake a cake you need to know what component parts go into making the cake. Software is no different, except the ingredients list for software is the SBOM. Now imagine you hear about contaminated sugar at your local supermarket. You start to worry: did my cake contain any of that tainted sugar? Your ingredients shopping list will tell you if you bought any suspect sugar from your supermarket. It is no different when a new software vulnerability is announced: your SBOM will indicate which of your products, if any, contain the affected component. An SBOM is the answer to the question: How do I know if my software is affected? EmbargoGate needs one too. (A reminder: EmbargoGate API is a reference specification, not a live product.) So we all know roughly what goes into a list of cake ingredients, but what about the SBOM list of software ingredients? What's in there?

## What's inside an SBOM

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) published its updated [2026 Minimum Elements for a Software Bill of Materials (SBOM)](https://www.ic3.gov/CSA/2026/260729.pdf) on July 29, 2026. It replaces the original document published by the U.S. National Telecommunications and Information Administration (NTIA) in 2021, [The Minimum Elements For a Software Bill of Materials (SBOM)](https://www.ntia.gov/files/ntia/publications/sbom_minimum_elements_report.pdf). The 2026 list has 17 data fields and 6 practices (see Appendix A, Table 1).

Data fields:

Part one, SBOM Metadata (9), describe the SBOM document itself:

- SBOM Author
- SBOM Author Signature
- SBOM Data Format Name
- SBOM Data Format Version
- SBOM Generation Context
- SBOM Timestamp
- SBOM Tool Name
- SBOM Tool Version
- SBOM Version

Part two, Component Data (8), describe each component:

- Component Producer
- Component Name
- Component Version
- Component Identifiers
- Component Hash Value
- Component Hash Algorithm
- Component License
- Component Dependency Relationship

Practices and Processes (6), describe how SBOMs are handled, so they're not fields in the file:

- Accommodation of Updates to SBOM Data
- Coverage
- Distribution and Delivery
- Explicitly Identifying Unknown Information
- Frequency
- Machine-Processable Data

### Package-URLs (PURLs): What problem do they solve?

The problem is that vulnerability databases and SBOMs would have to name packages in exactly the same way, but they don't. So we need a guaranteed way to identify them. By using a PURL, we can be sure we have exactly the right package. And this brings us back to our tainted sugar analogy: the same sugar can be called different things in different shops, so you need something that doesn't change, like a barcode. A PURL is like a barcode for software packages. Here's a quick example to illustrate how PURLs work: `pkg:pypi/requests@2.31.0`

| Part       | Meaning                                 | Sugar analogy           |
| ---------- | --------------------------------------- | ----------------------- |
| `pkg`      | This is a package identifier            | This is a barcode       |
| `pypi`     | The ecosystem: the Python Package Index | Which supermarket chain |
| `requests` | The package name                        | The product             |
| `2.31.0`   | The version                             | The batch number        |

CISA names PURL as one of the common identifiers for the Component Identifiers field.

## What EmbargoGate ingests

SBOMs play a key role in the EmbargoGate API workflow. When a submitter sends an OpenVEX advisory (a VEX document; VEX stands for Vulnerability Exploitability eXchange), the first step is to link it to its respective SBOM. If you recall the tainted sugar analogy, the advisory would be the recall notice and the SBOM the ingredients shopping list. EmbargoGate checks one against the other to confirm which products are affected. The advisory carries the SBOM's digest in the `sbom_digest` field. EmbargoGate records it at intake and checks it again before every state change. This ensures nobody can swap in an altered list to hide an affected component. Once the advisory is `VERIFIED`, and the coordinator is satisfied that the vendor is working on a patch, the advisory can move to `EMBARGOED` (scope `advisory:embargo`).

### How it arrives

Before any of that can happen, we have to get the SBOM into the system. The submitter uploads it with `POST /sboms` (scope `sbom:write`). SBOM files are either CycloneDX or Software Package Data Exchange (SPDX) JSON files. I will cover this in more detail in a later post. For now though, you just need to know that they are two standard formats for writing an SBOM. The file is limited to a maximum of 10 MB in size. It is signed with Sigstore Cosign. If the signature does not match the submitter's identity, the upload gets a `422`. This is the CISA "SBOM Author Signature" element in action. Order matters: upload the SBOM first, then submit the advisory with its digest, or `POST /advisories` fails with `422` (see [my OpenAPI post](/posts/openapi-first-spec/)).

## Why parsing an SBOM needs a sandbox

An SBOM is a file written by someone else. That means we have no control over the size of the file or the contents. Without safeguards, a malicious actor could submit a huge file or a file which is nested a million times, all of which would consume massive amounts of memory and central processing unit (CPU) resources during the parsing process.

### Enter the doorman

Back to the cake analogy: imagine if the ingredients shopping list was thousands of pages long. We would never have the time or focus to read all of it. What we need is a doorman, someone who can make sure that not too many lists get to us and that they are not beyond a certain size. In EmbargoGate, our doorman is the file size cap of 10 MB. This stops the files being too big and unmanageable. Next, we have a rate limit of 60 uploads per hour. This stops a client from flooding the door with too many files. Then comes the sandbox.

### The sandbox: memory and CPU limits

However, a small file can still be a trap. One nested a million levels deep slips past the size cap, which is exactly what the sandbox's limits are designed to catch. The untrusted file is opened in a separate closed-off space with memory and CPU limits. The parser there cannot access other parts of the system or the network. This is by design. At this stage, if something were to go wrong, the damage stays in the sandbox. For the contaminated sugar analogy, the sandbox would be a separate room with a timer where you could look over the ingredients shopping list in peace.

### Time is of the essence

Why bother? Because time is of the essence when dealing with a potential vulnerability. The safeguards we built into EmbargoGate keep things up and running and limit delays.

## Wrap-up

So what is an SBOM? An SBOM is like an ingredients list for a recipe. It lists all the component parts of your software, so if there is a problem with any of them, they are easy to pinpoint.

_Coming up next: VEX._
