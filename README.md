# buildmedic-demo

Demo repository for [BuildMedic](https://github.com/Lawoley/buildmedic), the first responder for failed CI builds.

This repository exists to fail in controlled ways, so BuildMedic has real failed workflow runs to detect and diagnose. Its CI workflow runs a small Python test suite in which one test fails deliberately with a `ZeroDivisionError`.

Nothing here is production code. For the agent itself, its safety model and how to run it, see the BuildMedic repository.
