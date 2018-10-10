# EpubCheck developers meetings

* [Oct 8, 2018 – developers meeting](#2018-10-08)

## 2018-10-08

**Participants**: Avneesh, Daniel, Romain.

### Topic: work plan until December

1. set up infrastructure.
    * Organize the issues + review the labelling strategy
    * Move the repository to W3C.
    * Do we need to rename the Java namespaces (legacy adobe and IDPF names). This can be handled in phase 2 during the code clean up.
    * Infrastructure work can start Before TPAC 
2. Maintenance release for existing fixes (v4.10)
    * Deadline is November.
3. EPUBCheck updated to EPUB 3.2 - alpha release.
    * In December or early January.

### Topic: development “infrastructure”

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
 
### Topic: communication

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
