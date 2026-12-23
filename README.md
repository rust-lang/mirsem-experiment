# mirsem-experiment

This repository is to serve as a collaborative space to explore what a formalized MIR semantics might look like.

## Motivation

The rise of AI agents has led to an increased interest in formal verification, often in [Lean](https://lean-lang.org/).
To formally verify Rust programs, it is first necessary to define the formal semantics of Rust, which for us means specifying the formal semantics of MIR (Rust's mid-level intermediate representation).
For this, one has to specify what each MIR instruction is supposed to be doing.
Then, this can be used as the foundation for proofs that Rust programs have one's desired properties.

Rust already has several projects that try to define the semantics of MIR or Rust more broadly. We call these our "ground truths." These include:
* [the Rust reference](https://doc.rust-lang.org/reference/) / [FLS](https://rust-lang.github.io/fls/). These are English documents which aim to describe the semantics, at the surface level. But it is not always as precise or complete as is needed, especially around the semantics of unsafe code and MIR, which is a problem since we aim to give MIR semantics. Additionally, it being written in English means it needs to be interpreted properly (a process known as "rules-lawyering"). These documents however do define important *guarantees* of Rust, e.g. around layouts.
* [Miri](https://github.com/rust-lang/miri). Miri is an interpreter for Rust, operating on the MIR level. It defines semantics for Rust MIR "by interpretation." Miri is quite complete, and used in practice, but is written with performance and modularity in mind, which makes it hard to "extract" the formal semantics out of its interpreter.
* [MiniRust](https://github.com/minirust/minirust). MiniRust is, in some sense, a "mini" version of Miri. It also defines the semantics of Rust through interpretation, but it is intended to be easy to read and understand, and not optimized for performance. It is also written in a very limited subset of Rust, which makes it very close to a mathematical definition. But MiniRust does not (yet) support all Rust features, lagging behind Miri.
* "what [`rustc`](https://github.com/rust-lang/rust/) actually does." Of course, we can look at how Rust code is compiled to understand what it means. But in particular for unsafe code, looking at what the compiler does is not sufficient, as the compiler can erase UB during its compilation.
* Ongoing discussions, like in the [Rust Zulip](https://rust-lang.zulipchat.com/#narrow/channel/136281-t-opsem) and the GitHub [issue trackers](https://github.com/rust-lang/unsafe-code-guidelines/issues/). These are often useful for understanding the intended semantics of particularly gnarly cases, but the discussions are often still ongoing. And there are many more open questions that are not yet being discussed.

This leads to the current situation where anyone wishing to do formal verification of Rust needs to first put in a lot of labor to have a semantics, before they can prove their program correct against it. It is necessary to analyze the ground truths mentioned above, and to make decisions where these disagree or are imprecise.

This project aims to help here, by providing a space where we can build such a semantics together, once, and make the right decisions.

## Goals and Non-Goals

The primary goal of this repository is to develop a Lean artifact that captures the current best understanding of what Rust's semantics are. We choose to target Lean for now since it is quickly showing to be the dominant theorem prover for both mathematics and also program verification.

We want our Lean artifact / semantics to
* cover a large enough subset of Rust MIR to allow the verification of real-world programs out there.
* provide a ready-to-use "import pipeline" with which a Rust program can be imported into Lean.
* be human-readable and human-*auditable*. Eventually, we want it to be human-*audited*, but this can happen over time.
* cite its sources, and document how conflicts between different ground truths were resolved, if applicable.
* be the *current best understanding* of what Rust's semantics are, and we intend that code proven correct under our semantics is not miscompiled by `rustc` (bugs in `rustc` notwithstanding).

Note that we do **not**:
* intend our artifact to become *the official semantics* of Rust. This repository is an experiment, and it aims to write down the current best understanding of `t-opsem` and the community.
* make any stability guarantees. Rust's semantics are sometimes deliberately left unspecified, to allow evolution. We aim to evolve alongside it, which means that the semantics in here may change. We might also make changes in case our understanding of Rust's semantics changes, even if the ground truths themselves haven't changed.
* intend to speak on behalf of any Rust team. This repository is an experiment, although under the loose supervision of `t-opsem`. Nothing in here represents an official Rust decision or guarantee.
* plan to give semantics for e.g. the surface language. We target MIR, and plan to use the Rust compiler to obtain this MIR, given a Rust crate.

## LLM Policy

We expect that AI tools will play a large role in the future of program verification, since they are able to write complex correctness proofs for large programs, much faster than humans could, and that such proofs don't have to be trusted (as proof checkers handle that for us). We also expect AI tools to be involved in the creation of this artifact. But our artifact requires some extra care, since the semantics serve as the foundation for all proofs built on top of it.

To allow for rapid prototyping, and as part of this experiment, our LLM policy is very permissive. AI use is **allowed**, subject to the following restrictions:

* Artifacts primarily intended for human consumption **must be human-written**. When LLM text is included in them, it must be properly marked, usually by starting with a :robot: emoji and a clear end indicator.
  + Artifacts falling under this policy include this `README.md`, discussions on Zulip or other discussion boards, as well as GitHub issue and pull request descriptions and discussions.
  + This also includes comments in code, in particular the comments which explain how conflicting ground truths are resolved. Since AI can make mistakes, especially around citing its sources properly, it is particularly important that these are clearly marked, so that they can be reviewed accordingly.
  + The policy is interpreted rather permissively. The following example PR description is **permitted** under the policy:
    > The following PR adds the semantics for feature XYZ, lightly reviewed. For more information, see the following AI-generated info:
    > 
    > :robot: [...]
    
    Even this is allowed:
    > :robot: This PR, opened by an agent of $USER on their behalf, contributes the semantics for feature XYZ. [...]
* We expect a majority of the code in this repository to end up at least partly AI-generated. This means that AI disclaimers are **not required**. Instead, please indicate how "confident" you (the human) are in your changes / new semantics. Did you review every line, a few critical parts, or none at all?
  + The default, in the absence of declarations to the contrary, is that code is AI-written and not reviewed by a human.
  + Note that such "review declarations" must be written by you. They **may not** be authored by an AI agent "acting on behalf of its operator." As such, a PR with an entirely AI-generated description is presumed to be entirely human-unreviewed.
* We plan to annotate the Lean artifact for its human audit status. There will probably be some sort of metadata that tracks which parts of this repository have been reviewed by a human. For this, human review means *human* review: Someone needs to read and understand every single line of the semantics and the reasoning behind them, and judge it as proper. Obviously, AI agents are **banned** from adding such human review markers.
  + There might also be AI review markers. These can be added by AI agents, but only after the agent has conducted such a review.
  + We are still in the process of figuring out what shape these markers will take, and how to best view/edit them.

The goal of this policy is to allow rapid experimentation while setting a path for producing high-quality, trustable code. This means that we might sometimes "accept" slop, if there is a plan for improving it eventually, as long as it remains easily recognizeable which parts are well-reviewed and which ones are not.
