
### Copper v0.2.3 Release Notes

We are pleased to announce the release of Copper v0.2.3, which includes several new features, enhancements, and bug fixes. Below is a summary of the key changes in this release:

#### New Features
- **SN754410 Driver Support [#40](https://github.com/copper-project/copper-rs/pull/40):** Added a new driver for the SN754410 motor driver. This driver allows easy integration with motor control applications, providing robust support for H-bridge motor control on a wide range of systems. _This driver is fully compatible with the BalanceHAT._
- **ADS7883 Driver [#39](https://github.com/copper-project/copper-rs/pull/39):** Introduced a driver for the ADS7883, a 12-bit SPI ADC. This addition includes comprehensive documentation in the README to facilitate setup and integration. _The ADS7883 driver is also compatible with the BalanceHAT._

#### Enhancements
- **macOS Development Support [#25](https://github.com/copper-project/copper-rs/pull/25):** Copper can now be developed on macOS! The CI/CD pipeline has been updated to support macOS, ensuring cross-platform compatibility for all users.
- **cu29_clock Enhancements [#32](https://github.com/copper-project/copper-rs/pull/32):** Added a division feature to the cu29_clock, allowing more granular time management and synchronization within the Copper runtime.
- **Structured Log Index File in Debug Mode [#30](https://github.com/copper-project/copper-rs/pull/30):** Removed the requirement for an index file in debug mode within struct_log, simplifying the debugging process ie. only the config and the executable needs to be deployed for the debug build and you get a standard debug text logging. 
- **Logging Slabs Addition [#24](https://github.com/copper-project/copper-rs/pull/24):** The current unified logger works with big memory mapped files. Initially we thought we could rely on the mmap resize feature of the kernel api but it just doesn't work. We are reverting into building "slabs", ie dividing the data logger into large files. Those files can be concatenated and read or directly read from the log exporter. 

#### Bug Fixes
- **Compilation Feedback Adjustments [#33](https://github.com/copper-project/copper-rs/pull/33):** Moved compilation feedback from standard output to standard error to better align with conventional logging practices.
- **Flush and Core Dump Fixes [#29](https://github.com/copper-project/copper-rs/pull/29):** Resolved issues where changes after a section flush could cause a core dump, improving the stability of the logging system.

#### Infrastructure and CI/CD
- **CI/CD Pipeline Enhancements [#25](https://github.com/copper-project/copper-rs/pull/25):** Added macOS support to the CI/CD pipeline, ensuring better cross-platform compatibility.
- **Removed 'Continue on Error' in CI/CD [#36](https://github.com/copper-project/copper-rs/pull/36):** Addressed a CI/CD issue where the pipeline was green while failing Oo.

#### Refactoring and Internal Changes
- **Unified Logger Refactor [#27](https://github.com/copper-project/copper-rs/pull/27):** Refactored the Unified Logger to introduce a dual-slab logging system, improving performance and eliminating the need for remap/resize operations.

- **Runtime Loop Enhancements [#21](https://github.com/copper-project/copper-rs/pull/21):** Added a new notion of loops in the runtime plan, setting the stage for more flexible and powerful runtime behavior.

---

_If you're looking to build your own interfacing with the SN754410 or ADS7883 drivers, we share detailed connectivity schematics with a Raspberry Pi to help you get started._

We recommend updating to this latest version to take advantage of these improvements. As always, please refer to the updated documentation and release notes for detailed information on how to integrate these changes into your projects.

If you have any questions or need further assistance, feel free to reach out to our support team.

