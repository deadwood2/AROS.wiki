## This document describes proposed changes needed for running ARMHF binaries between two repositories

Abbreviations used:
* ADT - refers to AROS Development Team repository (https://github.com/aros-development-team/AROS)
* dd - refers to deawood2 repository (https://github.com/deadwood2/AROS)

As an outcome, a binary build from sourced of ADT repo should be able to run on system built from sources of dd repo and binary from dd repo should be able to run on system built from ADT repo.

State of builds:
* ADT - armhf is currently built in nightly builds and exposed to public. Changes to binary interfaces are (still allowed/not allowed anymore) TODO: Kalamatee please weight in on this
* dd - armhf is not built in nightly builds and is not officially supported or guaranteed stables. Changes to binary interface are still allowed.

## List of topics

1. ABI - calling convention.

Current call convention for armhf is as follows: For regcall functions, armhf SysV ABI is used to pass arguments with library base being passed as additional, last argument. For stackcall functions, armhf SysV ABI is used to pass arguments with library base being passed via R12 register (scratch register).

Currently both repositories have the same call convention.

Proposal: keep the convention unchanged OR if changes are needed align and implement the same changes in both repositories

2. Libraries "conflicts"

There is a set of libraries between dd and ADT which have the same name, same LVOs but they have different expectation from binary with regards to initialization of C library. In ADT they require the binary to initialize and share, while in dd in most cases they don't and don't require sharing. Due to this a binary from one repo using these libraries from another repo might behave in predictable way. Currently the following libraries are in this list: bz2, tiff, png, jpeg, z1, lzma, zsdt, lcms2, regina, freetype2, glu.

Proposal: implement dual-loading mechanism by which when dos detects binary from one repository it will the serve it (via OpenLibrary) above mentioned libraries from another one (which will have to be placed somewhere on disk, separate from "native" LIBS:)

3. Public SDK vs Private SDK

dd repo introduced a concept of private and public SDK, not publishing headers and linklibs for selected components (mostly kernel, oop and hidd drivers) in the builds. The reason for this was to allow a level of flexibility in changing internal and low level components. dd repo does not guarantee backwards compatibility for interfaces which are not published in the build. A side-effect is that mentioned elements cannot compiled outside of AROS build system and have to be is some way integrated into AROS repository. On the other hand ADT repo has all it's headers public and published. 

A problem my arise in future when a breaking change is done in dd repo in mentioned components. Such change is an allowed change from dd repo guarantees, but all elements are public in ADT, it would be considered a breaking change there.

Proposal1: Agree and document in ADT repo that SDK for selected components is not guaranteed to be backwards compatible

Proposal2: Port SDK solution from dd to ADT and hide part of SDK in the same way as in dd.

4. LVO differences

dd repo snapshoted the state of LVOs in 2019.

4.1 Exec

ADT repo moved the per task storage functions from exec.library to task.resource (2023). These changes were not reflected in dd repo.

Proposal: in ADT add private functions to exec that will call back to task.resource. in dd repo add functions to task.resource to call back to exec.

4.2 Freetype

There was a re-organization of LVOs in freetype2.library in 2021 in ADT repo. These changes were not reflected in dd repo.
Proposal1: return the LVOs in ADT repo to pre-2021 state
Proposal2: use "dual-loading of libraries" approach with freetype2.library (since it's already on the list of potentially impacted libraries)

4.3 Png

In 2024 an existing function in png.library was modified (using same LVO) because it could not work correctly due to C library dependency (it was broken before modification). This change is not needed in ADT repository.

Proposal: use "dual-loading of libraries" approach with png.library (since it's already on the list of potentially impacted libraries)

5. Structure differences
5.1 spintlock_t
5.2 struct MsgPort
5.3 struct Semaphore
