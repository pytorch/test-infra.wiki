Checking out the project repository is one of the most common operations in CI,
as almost all CI jobs need access to the source code.
For a large project with a long history such as Pytorch, this operation can take
a significant amount of resources in the form of computing time and transfer
volumes.
Our fork of [the checkout action](https://github.com/actions/checkout) adds a
few features to help reduce that resource consumption.
Here, we explain how to use it, how it works, and how to update the fork when
the upstream action has a new release.

## Quick Start

The fork may be used either directly as a replacement for the upstream checkout
action or via a reusable workflow.
We first describe the replacement of the upstream action and then list Pytorch
reusable workflows that make use of the fork to expose new capabilities.

### Replacement of actions/checkout

To benefit from our improvements, we need to take two steps.
First, we need to use our fork instead of the upstream action; second, we need
to activate the new features as appropriate.

#### Using the fork

To use the fork instead of the upstream action, replace the line
```
uses: actions/checkout@v4
```
with 
```
uses: pytorch/test-infra/.github/actions/checkout@main
```
or, if the workflow uses an explicit checkout of the `test-infra` repository as
many of the reusable workflows in the `test-infra` repository do,
```
uses: ./test-infra/.github/actions/checkout
```

#### Activating advanced features

To make full use of the features, we need to add filters that apply both to the
main repository and its submodules, as well as activating the single branch
feature. These are explained in more detail below in the How it works section.
To activate them, add the following to the parameters in the `with:` block that
follows the `uses:` line we replaced above:
```
with:
    single-branch: true
    filter: 'tree:0'
    submodules-filter: 'tree:0'
```

#### Example

A complete example for a step in a workflow is
```
    - name: Checkout PyTorch
      continue-on-error: true
      uses: pytorch/test-infra/.github/actions/checkout@main
      with:
        ref: ${{ github.event_name == 'pull_request' && github.event.pull_request.head.sha || github.sha }}
        fetch-depth: 0
        single-branch: true
        submodules: recursive
        show-progress: false
        filter: 'tree:0'
        submodules-filter: 'tree:0'
```

### Use in reusable workflows

For some of our reusable workflows, we offer a simplified model to benefit from
these checkout techniques.
The supporting workflows and actions take a new option `checkout-mode`, 
can be one of `normal` (behavior as upstream), `blobless` (use filter
`blob:none` for both the main repository and submodules), or `treeless` (use
filter `tree:0` for both).

To get the best benefit, use `checkout-mode: treeless` in their `with:` block.

#### Example

```
- name: Checkout PyTorch
  uses: pytorch/pytorch/.github/actions/checkout-pytorch@main
  with:
    no-sudo: true
    checkout-mode: treeless
```


## How it works

To speed-up the checkout action, we exploit internals of git to avoid
downloading data that is not needed.
In this section, we explain how exactly that works.
We also detail the available options and how to use them.

### Git background

> [!TIP]
> The information in this section stems from the excellent series on Git's
> database internals by Derrick Stolee (Part [I: Packed Object Store](https://github.blog/2022-08-29-gits-database-internals-i-packed-object-store/), [II: Commit History
> Queries](https://github.blog/2022-08-30-gits-database-internals-ii-commit-history-queries/),
> [III: File History Queries](https://github.blog/2022-08-31-gits-database-internals-iii-file-history-queries/),
> [IV: Distributed Synchronization](https://github.blog/2022-09-01-gits-database-internals-iv-distributed-synchronization/),
> [V: Scalability](https://github.blog/open-source/git/gits-database-internals-v-scalability/)).
> If you want to dive deeper into the understanding of Git, it is recommended
> reading.

#### How Git stores data

Git deals with exactly three kinds of objects: commits, trees, and blobs.
Blobs correspond to file contents, trees correspond to directories in a
filesystem and just like directories contain files and other directories, trees
contain blobs and other trees.
Commits contain the root tree reflecting the state of the working directory as
well as some metadata, such as author, committer, time of commit, and parent
commits.
By following the chain of commits along their parent relationships, we get the
commit graph that forms the history of a project.
It is worth noting that every commit contains the full contents of its working
directory, not only the delta to its parent's state.
However, internally Git avoids duplicate data storage for identical objects and
uses clever compression to achieve a relatively small data footprint while
maintaining high speed.

#### What happens on fetch

On a regular fetch, Git will download *all* commits, *all* trees, and *all* blobs
from *all* branches from the remote repository.
This has the benefit of making all further operations completely local, which
makes it a great default for developers that may be without access to the remote
server intermittendly and that need access to not only the latest state of their
project, but also its history.
However, it is less ideal for CI jobs that are carried out frequently and that
do not need access to the full history.

Git has various facilities to reduce the amount of data downloaded in a fetch.
One may restrict the download to a single branch, in which case commits that are
not part of that branch are ignored.
Another frequently used option is to do a shallow fetch, which limits the
dowloaded information to only one commit or a fixed number of consecutive
commits, for example the 10 most recent commits; this option usually implies
single branch as well.
A third way is to put limits on the kind of objects that are downloaded using
filters.
The [full specification for filters](https://git-scm.com/docs/git-rev-list#Documentation/git-rev-list.txt---filterfilter-spec) is quite powerful, but we are interested particularly
in `blob:none` and `tree:0`.

We call a clone performed with `blob:none` blobless.
It avoids downloading all file contents, while still getting all commits and
trees, allowing for operations like `merge-base`, as well as tests on the
presence of given paths.

We call a clone performed with `tree:0` treeless.
In addition to avoiding all file contents, it also does not download any trees,
i.e. no path information is available, but the history formed by all commits
is part of the download, still allowing for `merge-base`, but not for tests on
paths.

> [!IMPORTANT]
> In all of these cases, Git *will* download any data needed for future operations.
> In other words, if one does a checkout of a different branch, Git will download
> the corresponding information from that branch along with trees and blobs
> necessary to construct the working directory.

### How we use it

The upstream action already supports filters, but only for the main repository,
not for submodules.
It also supports single branch clones, but only for shallow clones, not when the
entire history is included.

To leverage the Git facilities described above, we fork the upstream action and
add two new options to it: `single-branch`, if set to true, will do a single
branch clone also for non-shallow clones;
`submodules-filter` allows setting filters for submodules.

These options are direct additions to the upstream options.
For reusable workflows, we simplify the use by introduction of a new option,
`checkout-mode`, which can be one of `normal` (behavior as upstream),
`blobless` (use filter `blob:none` for both the main repository and submodules),
or `treeless` (use filter `tree:0` for both).

## How to update to a new upstream version

The current version is based on version 6.0.1 of `actions/checkout` and was
added to the `pytorch/test-infra` repository in
[PR #7597](https://github.com/pytorch/test-infra/pull/7597).
To update to a new upstream release, start from an updated copy of the upstream
sources and cherry-pick the commits from that PR in order, adapting them
individually as needed.

The commits are as follows:

### Cleanup fork
This removes parts of the upstream sources that are not applicable, such as their contributions guide, and adapts the remainder of the code to the different directory layout dictated by the integration of several actions and other parts in the single `test-infra` repository.

### Add submodules filter
This commit adds the `submodules-filter` option, allowing for filtering also in submodules.

### Add single-branch fetch option
This commit adds the `single-branch` option, allowing for single-branch clones even in the case of non-shallow clones.

### Transpile
This commit adds the changes from the previous commits to the `dist/index.js` file and updates this `README.md` file with the documentation for the new options.
It should be created using the `npm run build` command in the checkout directory.

### Update README.md
This commit updates the README.md file with the information specific to this fork.
