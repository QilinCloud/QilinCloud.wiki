# Table of Contents

- [Cosmetic Patch](#cosmetic-patch)

***

In addition to our [contributing guidelines](https://github.com/QilinCloud/.github/blob/main/CONTRIBUTING.md) we have several topics explained on a more detailled level here.

# Cosmetic Patch

Changes that are cosmetic in nature and do not add anything substantial to the stability, functionality, or testability of Qilin.Cloud will generally not be accepted. Our rationales behind this decision:

We know this might be thinking, "sure, it might not be adding much value, but I already wrote the code, so the cost is already paid – by me – so why not just merge it"? The reason is that there are a lot of hidden cost in addition to writing the code itself.

- Someone need to spend the time to review the patch. However trivial the changes might seem, there might be some subtle reasons the original code are written this way and any tiny changes have the possibility of altering behaviour and introducing bugs. (For example, do you know if self.name= and assign_names doesn't depend on controller_name being set? The reviewer does not know it – so he has have to look it up and make sure. Also, there might  failure associated with this PR, it's probably a random failure, but he has have to investigate to be sure). All of these work takes away time and energy that could be spent on actual features and bug fixes.
- It creates noise. There are a lot of people watching these repositories – these people will get an email from github everytime someone opens a new issue, comment on a ticket, etc. They do this (probably) because they want to watch out for PRs and issues that they care about, and these PRs will further lower the signal-to-noise ratio in these notification emails.
- It pollutes the git history. When someone need to investigate a bug and git blame these lines in the future, they'll hit this "refactor" commit which is not very useful.
- It makes backporting bug fixes harder.

Theses are just some examples of the hidden costs that are not so apparent from the surface.

It's awesome that you want to contribute to Qilin.Cloud, please keep the PRs coming!