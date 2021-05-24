# Prerequisites
_For EC2 instance, please see next section._
* Install [Rust](https://www.rust-lang.org/en-US/install.html). (after first command `run source $HOME/.cargo/env`)
* Install [Nightly Rust](https://doc.rust-lang.org/1.5.0/book/nightly-rust.html) - **don't install multirust**.
* Install GCC (check depending on your OS): E.g. `sudo yum install gcc`.
* Install lib GMP (check depending on your OS): E.g. `sudo yum install gmp-devel`.
* Install Neon (if necessary) `npm install --global --save neon-cli@0.8.1`
* Install [IntelliJ community edition](https://www.jetbrains.com/idea/download/#section=mac).
* Install [IntelliJ Rust](https://intellij-rust.github.io/).
* Set-up IntelliJ to use nightly, see Install instruction "Setting up nightly builds" [here](https://intellij-rust.github.io/).
* Install [Cargo fmt](https://github.com/rust-lang-nursery/rustfmt).

# EC2 Instance
```bash
sudo yum install git
curl https://sh.rustup.rs -sSf | sh
curl -s https://static.rust-lang.org/rustup.sh | sh -s -- --channel=nightly
sudo yum install gcc
sudo yum install gmp-devel
```

# Contributor Workflow

The codebase is maintained using the "contributor workflow" where everyone contributes patch proposals using "pull requests". This facilitates social contribution, easy testing and peer review.

To contribute, the workflow is as follows:

* Fork repository _(If you are part of one of the KZen team, just clone the original repository)_.
* Create topic branch: `git checkout -b [TOPIC_NAME]`
* Compile: `cargo build` and **make sure to assign all compiler errors and warning(s)**. (If you have an error related to a remote git repository specified in Cargo.toml, you should run `cargo update`).
* Test: `cargo test` and **make sure to assign all compiler errors and warning(s)**.
* Run Cargo fmt on your repository: `cargo fmt --all -- --check` and **make sure to fix all suggestion(s)**.
* Commit patches: `git commit -m "This is my change"`
* Push changes to your fork: `git push`
* Create pull request: see [here](https://help.github.com/articles/creating-a-pull-request/).
* Document your pull request appropriately
* Assign your pull request to yourself
* Add reviewer(s)
