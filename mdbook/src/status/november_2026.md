# Status Update - November 2026
**By Ian McCormack and Molly MacLaren**

We are building BorrowSanitizer: an LLVM-based instrumentation tool for finding violations of Rust’s aliasing model in multilanguage applications. If you are new to the project, then we recommend checking out the [introduction](https://borrowsanitizer.com/intro.html) or our [first status update](https://borrowsanitizer.com/status/january_2026.html) before you continue.

Here's what we have been up to:

* We identified 124 new aliasing bugs, including one that triggered a miscompilation in [Hurl](https://github.com/Orange-OpenSource/hurl/issues/5414): an HTTP utility implemented in Rust. 

* We compared BorrowSanitizer against Miri and [CapsLock](https://dl.acm.org/doi/10.1145/3719027.3744861): an emulated RISC-V extension for finding aliasing bugs. BSan is 5.6$\times$ faster in wall-clock time per-library than Miri, and more than 2$\times$ faster than CapsLock, while using less memory than either tool.

* We compared our aliasing violation detection rate to Miri's, reproducing 96% of the aliasing violations from the [Tree Borrows](https://dl.acm.org/doi/10.1145/3735592) analysis and identifying over 4,000 aliasing violations where Miri halts on an unsupported operation (e.g. FFI).

* Co-author Molly MacLaren gave a [recorded talk](https://youtu.be/T5wRxD8uzn8) on Tree Borrows, BorrowSanitizer, and the above evaluations at UW-Madison.

We also have a preprint describing our architecture and our results. You can read it [here](../pdfs/borrowsanitizer.pdf), and it will soon be available on arXiv. This was coauthored with two of our summer research students, [Rafayel Amirkhanyan](https://github.com/Gitter499) and [Ryan Hung](https://github.com/vnt1c); [Shinhae Kim](https://shinhae-kim.github.io), a collaborator from Cornell; and our advisors, [Jonathan Aldrich](https://www.cs.cmu.edu/~aldrich/) and [Joshua Sunshine](https://www.cs.cmu.edu/~jssunshi/). 

### Finding New Bugs
We ran BorrowSanitizer on more than 440,000 tests from 25,352 libraries derived from the evaluation datasets of CapsLock and [MiriLLI](https://arxiv.org/abs/2404.11671v5). We are in the process of filing reports for the 124 unique, previously undiscovered bugs we identified from BorrowSanitizer's output.

From the reports made so far, we identified a Tree Borrows violation that indicated a miscompilation bug in [Hurl](https://hurl.dev/), a library and CLI tool for making HTTP requests. Here's the snippet of code that caused the bug. See if you can spot the problem:
```Rust
/// Returns the connection identifier used by this libcurl handle.
fn conn_id(easy: &Easy) -> Result<i64, Error> {
  unsafe {
    let conn_id: curl_off_t = 0;
    let rc = curl_sys::curl_easy_getinfo(
        easy.raw(), 
        CURLINFO_CONN_ID, 
        &conn_id
    );
    cvt(easy, rc)?;
    Ok(conn_id)
  }
}
```
The variable `conn_id` is immutable, so Rust is allowed to assume that its value will never change. In release mode, the compiler can use this assumption to replace `Ok(conn_id)` with `Ok(0)`, removing an "unnecessary" memory access. 

This error is especially tricky to avoid in this situation because `curl_easy_getinfo` is a variadic function. The immutable reference `&conn_id` is silently accepted without any warning from the compiler. A new Clippy lint could help developers avoid this pattern.

This had an observable impact on the behavior of the application. We used an agent to create an input to Hurl's API that would trigger an assertion in release mode (see [#5414](https://github.com/Orange-OpenSource/hurl/issues/5414)). A certificate was used to validate the wrong connection, causing the operation to fail. This was originally reported privately to the maintainers, and has since been fixed. 

### Performance

We ran BorrowSanitizer, Miri, and CapsLock on the 100 most downloaded crates on crates.io and measured execution time, total wall-clock time, and memory usage per test and crate testbench. We used the geometric means of each ratio to BorrowSanitizer's metrics in the tables below:

| Miri's Ratio to BSan*   | Libtest execution | Wall-clock | Memory use |
|:---------------------------|------------------:|-----------:|-----------:|
| Geomean Per Test         |            11.18$\times$ |      6.98$\times$ |      4.62$\times$ |
| Geomean Per Crate      |            10.35$\times$ |      5.55$\times$ |      3.85$\times$ |

*BorrowSanitizer used an unoptimized sysroot in this comparison, as Miri disables optimizations by default.

| CapsLock's Ratio to BSan   | Libtest execution | Wall-clock | Memory use |
|:---------------------------|------------------:|-----------:|-----------:|
| Geomean Per Test     |            11.89$\times$ |      2.48$\times$ |      1.77$\times$ |
| Geomean Per Crate  |             9.54$\times$ |      2.12$\times$ |      1.73$\times$ |

Why is BorrowSanitizer so much more performant? Miri uses the same Tree Borrows analysis, but it does so inside an interpreter. CapsLock tracks lighter-weight capability metadata, but it depends on emulated hardware. BorrowSanitizer avoids both costs by instrumenting programs that run natively.

### Detecting Aliasing Violations

We evaluated BorrowSanitizer's output against the log output of Miri with Tree Borrows enabled, using data from the [artifact](https://zenodo.org/records/15002703) for the Tree Borrows paper. We ran BorrowSanitizer on 471,594 tests from this dataset.

BorrowSanitizer reproduced 96.36% of the Tree Borrows violations that Miri still reports on the latest nightly, among the test cases we could build. BorrowSanitizer also found aliasing violations in tests that Miri failed to fully execute: 2,387 that failed on unsupported FFI calls, and 1,699 that failed on other unsupported operations, such as sockets and inline assembly.

### Upstreaming
Our primary focus for December will be bringing our changes upstream. There are three steps to this process. 

The first step involves our retag intrinsics. We found a few soundness and performance bugs with these calls during our evaluation. Several issues have been fixed on our [`experimental`](https://github.com/BorrowSanitizer/bsan/tree/experimental) branch, which uses a custom build of Rust. For other issues, like [#431](https://github.com/BorrowSanitizer/bsan/issues/431), we have a fix locally that we are still validating. We are incrementally upstreaming these changes starting with [#166168](https://github.com/rust-lang/rust/pull/166168).

The second step will be adding BorrowSanitizer as an experimental component in nightly:
```sh
rustup +nightly component add bsan
```
We have approval for this (see [MCP #1041](https://github.com/rust-lang/rust/issues/164107)). As a prerequisite, we needed to fix an issue with our build process. To build BorrowSanitizer's runtime, we used to have to create a symlink into the source directory for LLVM's `compiler-rt`. However, modifying the source of an external dependency at build time is generally considered bad practice. To avoid this, we switched over to injecting our build logic via [a CMake option](https://cmake.org/cmake/help/latest/variable/CMAKE_PROJECT_PROJECT-NAME_INCLUDE.html#variable:CMAKE_PROJECT_%3CPROJECT-NAME%3E_INCLUDE). We are currently working on a "draft" of our changes to integrate BorrowSanitizer into Rust, which should be ready for review shortly. 

The last step will be merging our changes into LLVM. This will happen incrementally, starting with our instrumentation pass. As we mentioned in our [LLVM RFC](https://discourse.llvm.org/t/rfc-experimental-support-for-borrowsanitizer/90938), we will be adapting our current infrastructure into a general-purpose *ProvenanceSanitizer* framework that we can use to validate other aliasing semantics, like LLVM's `noalias`. This is a longer-term vision, though—we'll start with BorrowSanitizer's semantics and expand from there.

### Conclusion
That's all for now. You can reach our team [on Zulip](https://bsan.zulipchat.com). 