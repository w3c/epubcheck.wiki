# EpubCheck developers meetings

* [Nov 12, 2018 - developers meeting](#2018-11-12)
* [Nov 5, 2018 - developers meeting](#2018-11-05)
* [Oct 8, 2018 – developers meeting](#2018-10-08)

## 2018-11-12

**Pariticipants**: Daniel, Matt, Romain, Tom.

### Status of v4.1.0

Romain started to review issues and PRs. A deeper look at [#859](https://github.com/w3c/epubcheck/issues/859) indicates it's due to the schematron XSLT built in Jing. We have to take action since it's not only a development-time warning but will be rendered to users. Several solutions can be further explored; a mininmal repro project will be pushed to GitHub to file an issue with Jing.

### EPUB 3.2 implementation

Matt finalized the list of issues on the intermediary Google doc; all the required changes are now [filed in the tracker with the `spec: EPUB 3.2` label](https://github.com/w3c/epubcheck/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22spec%3A+EPUB+3.2%22+).

Old issues labelled as `3.1` have been moved to the `spec: EPUB 3.2` label; Matt will clean up the issues that are no longer relevant.

Tom and Daniel will review these issues, and can start taking on some of them.

### Project maintenance

Romain started renaming the [Github issue labels](https://github.com/w3c/epubcheck/labels), following the suggestions in [#862](https://github.com/w3c/epubcheck/issues/862). Missing labels will now be added.

The branching guide hasn't been written yet, but we don't need a common `3.2` branch. New features and bug fixes can be developed in their own branch, that will later be merge to the `master` branch. We are suggesting to use a lightweight naming convention for branches: `$type/###` where (`$type`) indicates the type of work (e.g. `feature`, `fix`, `chore`, `docs`) and `###` is either a short nickname or an issue number reference. The idead is to keep it simple, while making the branch name quickly understandable.

## 2018-11-05

**Pariticipants**: Avneesh, Daniel, Matt, Romain, Tom.

### Core team internal communication

We discussed how we wanted to organize the communication within the core development team:
- weekly text chats using DAISY's `#epubcheck` Slack channel
- ad-hoc audio calls when needed
- Slack is used mostly for transient communication
- Resolutions and important information should be summarized in the [[meeting minutes|Minutes]] on the wiki

We also discussed Slack best practices:
- we'll use a unique `#epucheck` channel as long as it works
- we may add additional feature-specific Slack channels if discussions become difficult to manage in a single channel
- we won't use Slack's threading functionality, which is deemed more confusing than useful
- significant message editing is discouraged, or should be explicitly mentioned in the main discussion thread
- we'll use explicit '+1' messages rather than thumbs-up emoji reactions to upvoting important decisions (for accessibility reasons)

### Issue tracker and project management

We discussed the issue labelling and potential use of a column-based issue management tool (Waffle, Zenhub, GitHub projects).
Zenhub might be too complex for our use; GitHub projects isn't accessible. For accessibility, we want all the information to be available from the standard issue tracker and labels.
Waffle could be a good option, as it is a pure visualization of GitHub's existing dataset.

Resolution:
- apply the labels proposed in [#862](https://github.com/w3c/epubcheck/issues/862) (pending comments from Daniel)
- stick to issues/labels/milestones as the primary source of information
- experiment with Waffle as an optional layer for visual issue management

### 4.1.0 release

Maintenance release, no big new features.
The task is basically to wrap-up the work done by previous maintainers (and contributors).
No plans to kill features like EDUPUB (yet).
We should check that no "invalid" EPUB 3.1 validation is introduced.

Romain will handle 4.1.0, getting help from Daniel or Tom only if needed.
The deadline is 3d week of November.

This task should not delay the work on EPUB 3.2.

A quick developers guide should be written on how to manage branches for working on multiple versions/features in parallel.

### Status udpate and onboarding experience from Daniel & Tom

Status: exploring the source code, existing pull requests, EPUB 3.2 specs.
Still quite low on the learning curve.
Discussion will continue on Slack; Romain will answer questions and/or setup audio calls when requested.

Tom looked at [issue #859](https://github.com/w3c/epubcheck/issues/859) and the warnings appear to be raised at instantiation (and not for each test run). To be investigated.

### Preparing and starting the work on EPUB 3.2

The first step is to identify the list of stuff that changed (compared to EPUB 3.0.1) and need to be implemented.
Matt will handle this task, with assistance from Daniel and Tom.
Initial work will be done based on an [Google Doc draft](https://docs.google.com/document/d/1kgoxSEhF_iTyixj6XaZIc0cgruBNNQknaif4fyXqKto/edit) created by Matt during the 3.1 work.

The basic workflow will be:
- identify a change requiring to be  implemented in epubcheck
- create a new issue
- someone else reviews and sets the label `accepted`
- someone voluntarily takes the issue, or we assign someone  during our weekly chat
- this person thinks about the issue, possibly discusses it, and then sets the `waiting for review` or `ready for implem` labels

## 2018-10-08

**Participants**: Avneesh, Daniel, Romain.

### Work plan until December

1. set up infrastructure.
    * Organize the issues + review the labelling strategy
    * Move the repository to W3C.
    * Do we need to rename the Java namespaces (legacy adobe and IDPF names). This can be handled in phase 2 during the code clean up.
    * Infrastructure work can start Before TPAC 
2. Maintenance release for existing fixes (v4.10)
    * Deadline is November.
3. EPUBCheck updated to EPUB 3.2 - alpha release.
    * In December or early January.

### Development “infrastructure”

To help us triage GitHub issues, create "epics" meta-issues (group related issues, identify dependencies / development critical path, manage separate Pull Requests, etc.), and ultimately assign tasks / action items within a timeline, using:
- GitHub [milestones](https://github.com/IDPF/epubcheck/milestones)
- GitHub [labels](https://github.com/IDPF/epubcheck/labels)
- possibly GitHub [projects](https://github.com/IDPF/epubcheck/projects)

...but there are also more powerful alternatives:
- [Huboard](https://huboard.com)
- [ZenHub](https://www.zenhub.com)
- [Waffle](https://waffle.io)
- [Trello](https://trello.com)

Romain knows Huboard; Daniel knows ZenHub; We all know Waffle, Trello, GitHub Projects.

**Proposal** (to be discussed further): exclude Trello (too disconnected from GitHub, more suitable for higher-level project management), exclude Waffle (there are slightly better alternatives than this simple GitHub "overlay"), exclude GitHub Projects (limited feature-set), consider Huboard and Zenhub (we need to verify accessibility).

**ACTION ITEM**: Avneesh to check screen reader accessibility of the current [Github Projects](https://github.com/IDPF/epubcheck/projects/2) (Avneesh already uses GitHub issue tracker label-based filtering, etc.)

**ACTION ITEM**: Romain to explore ZenHub and setup a test instance

We discussed the human resources needed to achieve the EPUB 3.2 milestone.
**ACTION ITEM**: Romain should get in touch with the team and kick-off the development.
 
### Communication

Communication channels for development team:
- the development team can use the #epubcheck Slack channel (in the _daisy-dev_ orgnization)
- + ad-hoc audio calls when necessary
- setup a weekly timeframe for developers chat
- the discussions will be summarized and published on a wiki page, under the heading of the date of call/interaction.
 
 
Communication call with steering committee:
- schedule a monthly audio call on Zoom.
- Create EPUBCheck twitter account? (requires approval of Luc/Tzviya). Its objective is to keep the public updated about the technical developments.
- We should formulate plan for providing some light weight updates that can be used by Luc/Tzviya for marketing. It may be posted on a blog or news, social media page etc.

**ACTION ITEM**: Avneesh to get in touch with Luc and Tzviya to invoke discussions on these topics.
