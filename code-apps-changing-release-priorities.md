# When Priorities Change Mid-Release: Lessons from Power Apps Code Apps

Building an application is one challenge. Keeping its changes organized when business priorities shift is another.

I encountered this while developing a project management and prioritization tool for a client. The application began in App Builder, and we transitioned it into Power Apps Code Apps as development continued.

The interface became a significant part of the experience: a dashboard-style application that brought project information and prioritization into a more visual, interactive workspace. But as the application developed, I found myself spending more time thinking about what happened behind the interface.

How could I keep development work, GitHub branches, and Power Platform releases aligned when the next priority changed?

## When the next release changes

Consider a simplified example.

I am working on Feature A for an upcoming release. Development is underway, but the feature is not ready to ship.

Then a business priority changes. Feature A needs to pause, and Feature B needs to move through testing and deployment first.

The request sounds straightforward: pause one change and deliver another. Technically, it raises several questions:

- What is the correct starting point for Feature B?
- Does the development environment already contain unfinished work from Feature A?
- Which version of the app should be included in the release?
- After Feature B ships, how do I resume Feature A without losing the newly released changes?

This was the part I found difficult. Keeping work on separate branches helps, but I still need to know how those branches relate to the application versions deployed in each environment.

## A branch and an environment represent different things

GitHub records source changes and allows work to develop on separate branches. Power Platform environments contain deployed application and solution components.

Those are related, but switching a Git branch does not automatically make a deployed environment match that branch.

That distinction becomes particularly important when unfinished work has already reached a shared development environment. Starting an urgent change from a clean source baseline does not, by itself, prove that the solution being promoted contains only that change.

The release process needs to account for both the source being built and the components included in the deployment.

## The workflow I am working toward

The approach I am refining starts with an identifiable released baseline.

When a new priority interrupts existing work, I want to preserve the unfinished changes on their branch, then begin the urgent work from the appropriate approved baseline. Before deployment, I need to verify that the release candidate contains the intended changes and any required dependencies.

After that release, the paused branch needs to incorporate the released updates before development continues. That may involve resolving conflicts and retesting behavior where the two changes overlap.

I also want a simple record connecting each release to its source revision, solution version, and target environment. That provides a concrete answer to a question that otherwise becomes surprisingly difficult: “Which version are we looking at?”

## Where GitHub Copilot fits

I use GitHub Copilot during development. It helps me make changes, but I still need to review their scope.

A change that looks small in the interface may touch shared components or behavior used elsewhere. Keeping commits focused and reviewing the differences makes it easier to understand what belongs in a release and what should remain paused.

The release decision still requires understanding the application and its dependencies.

## What I am learning

My experience with Code Apps is teaching me to treat release management as part of application design.

The interface matters, but so does the ability to pause work, respond to a new priority, release the right changes, and return to unfinished development with confidence.

That is the workflow I am continuing to refine: making each release understandable and traceable, even when the business changes direction.
