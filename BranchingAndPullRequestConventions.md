This page describes how to work in our git branching and review process. 

# Definitions

<img src="./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg" width="90">Emphasizes that this rule must be enforced  
<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> Emphasizes that the rule should be attempted whenever possible and appropriate  
![NEVER.svg](./attachments/NEVER-bb808f0a-235f-48ac-b954-6c09a5d89c9c.svg =90x) Emphasizes that this action must not happen  
![DO NOT.svg](./attachments/DO%20NOT-83cf86bc-87c5-4b60-babb-06d354757c36.svg =90x) Emphasizes that this action must not happen  
![AVOID.svg](./attachments/AVOID-f81a8b93-12a7-4e78-9173-829e1c2c779d.svg  =90x) Emphasizes that the action should be prevented, but some exceptions may exist  
![EXAMPLE.svg](./attachments/EXAMPLE-831ee2f8-2762-4b46-83b8-33f5406f0c9e.svg =90x) Illustrates a rule or recommendation  
![REASON.svg](./attachments/REASON-68463b99-f90f-46fb-b08f-e7093ecd7c0f.svg =90x) Explains the thoughts and purpose behind a rule or recommendation  

`[someVariable]` An optional variable

# Branching Structure

- master
- development
- feature/
  - feature/123_SomeFeature_tb
- task/
  - task/123_SomeFeature/
    - task/123_SomeFeature/321_SomeTask_tb
- hotfix
  - hotfix/891_SomeHotfix_tb
- release/
  - release/v0.0.2

# Naming Conventions

## Features

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) name the branch as follows `feature/featureId_FeatureName_owner`
![EXAMPLE.svg](./attachments/EXAMPLE-831ee2f8-2762-4b46-83b8-33f5406f0c9e.svg =90x) `feature/321_MeaningfulFeatureName_tb`
![REASON.svg](./attachments/REASON-68463b99-f90f-46fb-b08f-e7093ecd7c0f.svg =90x) helps to keep branch names unique in a standardized way and helps to identify the task linked to the branch

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) use PascalCase for the `FeatureName`

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> to use a meaningful name for the `FeatureName` it does not need to be equivalent to the name of the feature in the Sprint

![AVOID.svg](./attachments/AVOID-f81a8b93-12a7-4e78-9173-829e1c2c779d.svg  =90x) using more than 30 characters for the `FeatureName`

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) use the abbreviation of the owner in lowercase for the `owner`

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) link the task to the created branch

## Tasks

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) name the branch as follows `task/featureId_FeatureName/taskId_TaskName_ownerAbbreviation `
![EXAMPLE.svg](./attachments/EXAMPLE-831ee2f8-2762-4b46-83b8-33f5406f0c9e.svg =90x) `task/123_SomeFeature/321_MeaningfulTaskName_tb`
![REASON.svg](./attachments/REASON-68463b99-f90f-46fb-b08f-e7093ecd7c0f.svg =90x) helps to keep branch names unique in a standardized way and helps to identify the task linked to the branch

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) use PascalCase for the `TaskName`

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> to use a meaningful name for the `TaskName` it does not need to be equivalent to the name of the task in the Sprint

![AVOID.svg](./attachments/AVOID-f81a8b93-12a7-4e78-9173-829e1c2c779d.svg  =90x) using more than 30 characters for the `TaskName`

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) use the abbreviation of the owner in lower case for the `owner`
![EXAMPLE.svg](./attachments/EXAMPLE-831ee2f8-2762-4b46-83b8-33f5406f0c9e.svg =90x) tb for Tobias Bollinger

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) link the task to the created branch

## Hotfixes

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> to fix only one issue per hotfix

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) name the branch as follows `hotfix/[taskId_]HotfixName_owner`
![EXAMPLE.svg](./attachments/EXAMPLE-831ee2f8-2762-4b46-83b8-33f5406f0c9e.svg =90x) `hotfix/321_MeaningfulHotFixName_tb` or `hotfix/MeaningfulHotFixName_tb`
![REASON.svg](./attachments/REASON-68463b99-f90f-46fb-b08f-e7093ecd7c0f.svg =90x) helps to keep branch names unique in a standardized way and helps to identify the task linked to the branch

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> to specify a task or feature id which is relevant to the hotfix

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) use PascalCase for the `HotfixName`

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> to use a meaningful name for the `HotfixName`

![AVOID.svg](./attachments/AVOID-f81a8b93-12a7-4e78-9173-829e1c2c779d.svg  =90x) using more than 30 characters for the `HotfixName`

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) use the abbreviation of the owner in lowercase for the `owner`

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> to link the task or feature relevant to the hotfix

## Pull Request

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> use the name of the the task/feature

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> link the relevant task/feature


# Branching Rules

## Features

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) create a new branch when working on a feature

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> creating a new task branch form the development branch
::: mermaid
graph LR;
development((development)) --> F1((123_FeatureA_tb))
development((development)) --> F2((124_FeatureB_tb))
:::

## Tasks

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) create a new branch when working on a Task.

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> creating a new feature branch from the relevant feature branch

::: mermaid
graph LR;
development((development)) --> F1((123_FeatureA_tb))
development((development)) --> F2((124_FeatureB_tb))
F1((123_FeatureA_tb))--> T1((321_TaskA_tb))
F1((123_FeatureA_tb))--> T2((322_TaskB_tb))
:::


## Hotfixes (Work in Progress)

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) create a new branch when working on a hotfix

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) create a new hotfix branch from the development branch
::: mermaid
graph LR;
development((development)) --> H1((123_HotfixA_tb))
:::

# Commit Message Conventions

[Teams Wiki Software Development -> General](https://teams.microsoft.com/l/entity/com.microsoft.teamspace.tab.wiki/tab::6f2398d1-94dd-4eb8-928b-49e440780848?context=%7B%22subEntityId%22%3A%22%7B%5C%22pageId%5C%22%3A2%2C%5C%22sectionId%5C%22%3A3%2C%5C%22origin%5C%22%3A2%7D%22%2C%22channelId%22%3A%2219%3Aef69c4d1a4d14b1c90c5c9b90ebda4f7%40thread.tacv2%22%7D&tenantId=150279cd-6cc0-4b0b-bd2c-f5cde99b0496)

# Review process

## Pull Request (PR)

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) create a PR for every new feature, every hotfix and every task.

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) create a PR for a new feature with the target branch development.

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) create a PR for a hotfix with the target branch development.

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) create a PR for a tasks with the target branch the corresponding feature branch.

![AVOID.svg](./attachments/AVOID-f81a8b93-12a7-4e78-9173-829e1c2c779d.svg  =90x) completing a PR without the approvement of two team members (you + another team member)

![AVOID.svg](./attachments/AVOID-f81a8b93-12a7-4e78-9173-829e1c2c779d.svg  =90x) completing the PR when the Quality Gate is unsuccessful

<img src="./attachments/TRY-106a6785-1924-4c2c-a626-19b382694d45.svg" width="90"> to write a description which describes the new state after the merge

![NEVER.svg](./attachments/NEVER-bb808f0a-235f-48ac-b954-6c09a5d89c9c.svg =90x) complete a PR which has open comments

## Features

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) review the written code of the feature PR yourself

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) let another team member test the code for his acceptance criterias and their automated tests.

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) squash the commits

::: mermaid
 graph LR;
rev(Self-review <br/> - qualitiy gate is green <br/> - code is sufficient commented <br/> - tests are green <br/> - check sourcecode quality)
  rev-- self-review finished -->rev2(Peer-review <br/> - test acceptance criterias <br/>- check sourcecode quality <br/> - test functionality <br/> - review the automated tests)
  rev2-- proposed change -->rev
  rev2-- authorize / finish PR -->done(( ))
:::
**After self review:**

- mark as approved
- add the reviewer to the PR

**Peer-review**
Possible outcomes:

- Approved: everthing is fine
- Approved with suggestions: no major issues / everything works. The task owner decides if changes are necessary
- Waiting for author: review needs to be discussed. It is also possible to report bugs and fix them in another Feature or in a Hotfix
- Reject: The PR must not be finished. A discussion why should follow a rejection.


## Tasks

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) let another team member review your code and test the changes

::: mermaid
 graph LR;
  dev(Development <br/> - implementing tasks)-- create PR / push changes -->rev(Self-review <br/> - qualitiy gate is green <br/> - code is sufficient commented <br/> - tests are green <br/> - everythings works)
  rev-- erros found  -->dev
  rev-- self-review finished -->rev2(Peer-review <br/> - test acceptance criterias <br/> - check sourcecode quality <br/> - test functionality)
  rev2-- proposed change -->rev
  rev2-- authorize / finish PR -->done(( ))
:::
**After self review:**

- mark as approved
- add the reviewer to the PR

**Peer-review**
Possible outcomes:

- Approved: everthing is fine
- Approved with suggestions: no major issues / everything works. The task owner decides if changes are necessary
- Waiting for author: review need to be discussed
- Reject: The PR must not be finished. A discussion why should follow a rejection.


## Hotfix (Work in Progress)

![ALWAYS.svg](./attachments/ALWAYS-2baee59d-42b6-404a-87a7-d649cb52963b.svg =90x) let another team member review your code and test the changes

::: mermaid
 graph LR;
  fix(Fix the bug)-- create PR / push changes -->rev(Self-review <br/> - qualitiy gate is green <br/> - tests are green <br/> - everythings works)
  rev-- erros found  -->fix
  rev-- self-review finished -->rev2(Peer-review <br/> - check sourcecode quality <br/> - test functionality)
  rev2-- proposed change -->rev
  rev2-- authorize / finish PR -->done(( ))
:::
**After self review:**

- mark as approved
- add the reviewer to the PR

**Peer-review**
Possible outcomes:

- Approved: everthing is fine
- Approved with suggestions: no major issues / everything works. The task owner decides if changes are necessary
- Waiting for author: review need to be discussed
- Reject: The PR must not be finished. A discussion why should follow a rejection.