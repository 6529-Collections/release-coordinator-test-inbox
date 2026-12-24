# Contributing to the Coordinator test inbox

This repository is a sandbox. Help make the sample easier to understand and check
offline. A passing example here says nothing about a real deployment.

## Contributing inference

Use only fictional sandbox examples. Start with
[`.github/workflows/submit-release-request.yml`](.github/workflows/submit-release-request.yml).

### Check a sample request against the workflow inputs

Read the input declarations and the [sandbox instructions](README.md). Draft a fictional
request on paper. Map each documented value to an input, its type and whether it is
required. Explain the separate roles of `request_id` and `request_json`.

Where the two sources disagree, cite both lines and propose a minimal documentation
correction. Never submit the example, create a ticket, post a comment to the inbox or
trigger a workflow.

You can give an AI agent this starting prompt.

> Check whether a reader can identify all required inputs from the sample documentation.
> Identify the relevant source and one counterexample to try. Give me a plan, the
> expected result and what remains unverified. Use only public material. Do not post,
> push or take any live action.

## Share your work

Keep any change to the sandbox. Propose shared Coordinator changes upstream. Include the
revision, a small example, how you checked it and any limits. For a larger effort, share
one result before asking people or agents to divide the rest. Review every suggestion
yourself. Sign off your own commits under the [Developer Certificate of
Origin](https://developercertificate.org/). Keep private data and security concerns out
of public reports.
