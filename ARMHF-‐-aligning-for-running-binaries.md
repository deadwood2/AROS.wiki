**This document describes proposed changes needed for running ARMHF binaries between two repositories**

Abbreviations used:
* ADT - refers to AROS Development Team repository (https://github.com/aros-development-team/AROS)
* dd - refers to deawood2 repository (https://github.com/deadwood2/AROS)

As an outcome, a binary build from sourced of ADT repo should be able to run on system built from sources of dd repo and binary from dd repo should be able to run on system built from ADT repo.

State of builds:
* ADT - armhf is currently built in nightly builds and exposed to public. Changes to binary interfaces are (still allowed/not allowed anymore) TODO: Kalamatee please weight in on this
* dd - armhf is not built in nightly builds and is not officially supported or guaranteed stables. Changes to binary interface are still allowed.

**List of topics**

1. ABI - calling convention.

Current call convention for armhf is as follows: For regcall functions, armhf SysV ABI is used to pass arguments with library base being passed as additional, last argument. For stackcall functions, armhf SysV ABI is used to pass arguments with library base being passed via R12 register (scratch register).

Currently both repositories have the same call convention.

Proposal: keep the convention unchanged OR if changes are needed align and implement the same changes in both repositories