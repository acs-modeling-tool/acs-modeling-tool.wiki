# The ACS Modeling Tool
The ACS methodology was initially published in [this article](https://ieeexplore.ieee.org/document/9497495) back in 2021, and in 2022, version "v0.99" of The ACS Modeling Tool was introduced in [this article](https://dl.acm.org/doi/10.1145/3550356.3559093) and quickly demonstrated in 5 minutes in [this video](https://www.youtube.com/watch?v=RT_9SuwAaRA). The current version is "v1.0" which improves on many things, including the appearance of ACS models. The work associated with this tool builds upon the initial release and also makes some substantial changes to the supported communication mechanisms and the type system. These changes to ACS and the results thereof are extensively described in [this project report](https://projekter.aau.dk/projekter/en/studentthesis/a-modeling-tool-for-system-of-systems(b51142c3-e698-41d2-bea6-716b8cc79461).html), which contains the most extensive description of ACS as of writing.

This tool facilitates communication-oriented modeling of system of systems. It loosely resembles UML and is built from UML using a profile and custom constraints. We extend Papyrus as that was the best-supported environment for building a diagrammatic, domain-specific modeling language.

![example_acs_new](https://github.com/acs-modeling-tool/acs-modeling-tool/assets/105488544/83dd1495-6f3b-4c55-a183-d9380b2c8fa4)

**Wiki contents:**
1. "[User guide](https://github.com/acs-modeling-tool/acs-modeling-tool/wiki/1.-User-guide)": Describes how to download, install, and use the pre-build releases of the tool, including a tutorial based on an example Library SoS.
2. "[Developer guide](https://github.com/acs-modeling-tool/acs-modeling-tool/wiki/2.-Developer-guide)": Describes how to set up a development environment for the tool, and what to be aware of while setting up the environment and during development.
3. "[Code structure](https://github.com/acs-modeling-tool/acs-modeling-tool/wiki/3.-Code-structure)": A description of the code base and what things do.
