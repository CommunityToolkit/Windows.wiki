Reviewing PR’s is essential before merging any changes regarding bug fixes, features, doc improvements etc. You can find the current list of PR’s [here](https://github.com/CommunityToolkit/Windows/pulls).

🌙 Each PR will also build [[Preview Packages]], so if you're familiar with NuGet and already using the Toolkit, you can easily try new features with these builds. Otherwise, to build a PR yourself, follow the steps below.
 

## Build Requirements

- Visual Studio 2022 (UWP & Desktop Workloads for .NET)
- .NET 6 SDK
- Windows App SDK
- Windows SDK 19041
- [Install GitHub CLI](https://cli.github.com/)

## Reviewing a PR 

* Open Command Prompt or [Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701?activetab=pivot:overviewtab)
* Locate the place where you want the WCT clone to appear by using the cd path. 
* Go to [Windows Community Toolkit](https://github.com/CommunityToolkit/Windows) repository.
* Clone the Windows Community Toolkit as per instructions in [Getting started](./Getting-started.md#cloning-the-repository).
* Checkout PR by using `gh pr checkout <PR #>`.
* Open a developer terminal, or a terminal with MSBuild in the path.
* Generate the Community Toolkit solution as per instructions in [Getting started](./Getting-started.md#running-the-sample-app).
* You will see the PR checkout branch in the bottom right corner of the Visual Studio page. (By default it should have been on the main branch but since the PR checkout command has been performed; therefore, it’s on the branch that is ready to be tested).
* Now select a platform from the dropdown and run the [Windows Community Toolkit Gallery App](https://apps.microsoft.com/detail/9nblggh4tlcq) as well. 
* Review and test the changes side by side.
* Once approved signoff by leaving feedback and results. 

:bulb:	List of [GitHub CLI Commands](https://cli.github.com/manual/gh) that can be useful to manage Pull Request. 

Overall, it is essential to make sure the PR is on the feature branch of the forked repository it does not contradict with any other changes. If it has multiple changes then make certain it is clearly stated in the [PR Template](https://github.com/CommunityToolkit/Windows/blob/main/.github/PULL_REQUEST_TEMPLATE.md) with the detailed information and all the requirements of the PR checklist have been fulfilled.

It is also significant to watch if the PR contains any breaking changes or not. If the PR contains a breaking change, check for the detailed description of the impact and migration path for the existing application.

:rotating_light: Breaking changes are likely to be rejected within minor release cycles or held until major versions. 
