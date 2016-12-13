# Intro

This page discusses the different ways you can get `clap` on your system to use with your application, along with the pros/cons of each.

## Using cargo

`clap` fully supports integration with `cargo`. The following are the different methods you can use to get `clap` with `cargo`.

### crates.io

The simplest method of including `clap` with your application is to place it in your `Cargo.toml` file

```
[dependencies]
clap = "^2"
```
Because `clap`'s major version is 2 it's recommended to use the `"^2"` version specifier in order to stick to the current release and avoid breaking changes. `clap` is still undergoing rapid development which include various bug fixes. Because `clap` follows [semver](http://www.semver.org) I will maintain every effort to **not** make breaking changes without a substantial deprecation warning beforehand (unless the change is a security or severe bug fix).

### git with github.com

If you prefer to use git, that is a possibility as well

```
[dependencies.clap]
git = "https://github.com/kbknapp/clap-rs"
```
This will track the master branch on github.com. Typically, the master branch stays in sync with the crate on crates.io. If you wish to follow a different branch, or revision you can use `cargo`'s `branch` or `rev` statements

```
[dependencies.clap]
git = "https://github.com/kbknapp/clap-rs"
branch = "dev"
rev = "0dc95d83c6d7a7f556784c6d3ea72ba3ebea44af"
```

This method can be used to track a very specific branch or revision. More information on `cargo`'s manifest format can be found on [crates.io](http://doc.crates.io/manifest.html)

## Using git

You can also clone the repository from github.com using the traditional `git` methods.

```
$ git clone https://github.com/kbknapp/clap-rs
$ cd clap-rs
```

This method is more useful for contributing to `clap` and not simply using it in your application.