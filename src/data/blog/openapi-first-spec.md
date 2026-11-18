---
title: "Writing my first OpenAPI spec"
description: "What goes into an OpenAPI 3.1 file, what the linter catches, and what the spec can't say, using the EmbargoGate API."
pubDatetime: 2026-11-18T19:35:00+01:00
tags:
  - api
  - openapi
  - embargogate
draft: false
---

## Introduction

OpenAPI is a standard format for describing every endpoint of an Application Programming Interface (API). A file written in this format is known as an OpenAPI document. It is designed so that both humans and machines can read it. It is often referred to as the "API contract". Although the docs describe the API, the project was missing an OpenAPI document, so I started to write one for a single endpoint, `POST /advisories`. EmbargoGate is a reference spec and not a live product.

## What's in the file

_paths > /advisories > post:_
This structure starts with `paths`, which refers to all the addresses in the API. `/advisories` isolates the one address in question here, namely, the resource address. `post` tells us what we do at that address; in this case, we create a new advisory.

_summary > operationId:_
These are two different types of labels. `summary` is used for humans, as in "Submit an advisory", and `operationId` is used for machines, as in `submitAdvisory`, which code generators use as a function name.

_security:_
The client needs both forms of security at the same time, which is why only one hyphen is used. This designates one entry and communicates that both (mutual Transport Layer Security (TLS) and a token with the `advisory:write` scope) are needed together. If there were two separate entries (two hyphens), either would be enough. One hyphen means AND, two hyphens mean OR. It's a tiny visual difference with a big security consequence.

```yaml
paths:
  /advisories:
    post:
      summary: Submit an advisory
      operationId: submitAdvisory
      security:
        - mutualTLS: []
          oauth2: [advisory:write]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/AdvisorySubmission"
```

_requestBody > $ref:_
I haven't written the body out here. `$ref` points to a description stored elsewhere in the file (under `components`). It works a bit like a footnote: you define it once and then refer to it from anywhere, so if another endpoint needs the same shape, there is no need for copying and pasting, which could result in more structural errors.

```yaml
components:
  schemas:
    AdvisorySubmission:
      type: object
      required:
        - sbom_digest
        - vex
      properties:
        sbom_digest:
          type: string
          pattern: "^sha256:[0-9a-f]{64}$"
        vex:
          type: object
          description: OpenVEX document
```

_AdvisorySubmission > sbom_digest and vex:_
Think of this like a wrapper or an envelope. OpenVEX has no field for the digest of the software bill of materials (SBOM), so instead of changing the vendor's document, the submitter puts it in an envelope. `AdvisorySubmission` is the envelope. It contains the `sbom_digest`, which the submitter writes on the envelope to say which SBOM this is about, and the `vex`, which is the vendor's OpenVEX document, inside the envelope, unchanged.

## What the linter caught (and what it didn't)

I checked the file with _Redocly CLI_, a command-line interface (CLI) tool that lints OpenAPI documents. It ran using the built-in recommended rules.

_Indentation:_ "bad indentation of a mapping entry". YAML Ain't Markup Language (YAML) is a text format where indentation shows structure, or in other words, the spaces are the structure. VS Code shows the line and column numbers, so I could see immediately where the structural problem was located. Later, I got the same message again, but this time the indentation was fine. The real cause was that I had put sample values in the schema. A schema describes what is allowed (type, format), not the value itself.

_License warning:_ One of the things that the recommended linter rules check is whether or not a license is present. I had not yet assigned one to the OpenAPI document, so I took the opportunity to do so. The document is now licensed under Apache 2.0.

Linters are designed to check structure, not meaning, so writers can make errors which the linter might miss. For example, I made a mistake in the description under `@id` and wrote that it was the ID that EmbargoGate gives the advisory, when, in fact, it is the submitter who assigns an ID to the Vulnerability Exploitability eXchange (VEX) document on submission. As the linter looks out for structure, there was no way it could flag this content issue, so although linters have their place as an extremely useful tool, writers still have to be careful.

## What the spec can't say

OpenAPI specs are great for the bare-bones facts that a developer would need when implementing the API — basically, the spec communicates the what. What it can't say is the why. That is where the docs come in. If the what represents the bones of the API, then the why represents the muscle, connective tissue and skin that sit on top. The docs tell a story, whereas the contract lists the parts. During implementation, a developer might want to know why things are done in a certain order. In EmbargoGate, for example, a submitter has to upload the SBOM with `POST /sboms` first, or the submission fails with `422`.

## Wrap-up

Great, so now we have an OpenAPI spec, but what do we do with it? The spec is the bare bones, the structure of the API. We have to get two things right at this stage, structure and meaning: we make sure that the YAML structure is correct by using a linter, and we proofread for meaning. Once the OpenAPI contract is ready, we can start adding some flesh to those bones by writing the docs. A developer is more likely to reach for the OpenAPI document first, and only when something is not clear, or they want to understand a process or the order of operations better, will they reach for the docs. The Quickstart in the docs will get them up and running once the implementation is ready.

_Coming up next: SBOMs._
