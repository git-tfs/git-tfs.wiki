The [[rcheckin]] command reads checkin information from git commit messages
with certain git commit messages.

* `git-tfs-work-item: <id>` will link the new changeset with the given work item and the default action type.
* `git-tfs-work-item: <id> <action>` will link the new changeset with the given work item and the given action type.
* `git-tfs-code-reviewer: <name>` sets the Code Reviewer field.
* `git-tfs-security-reviewer: <name>` sets the Security Reviewer field.
* `git-tfs-performance-reviewer: <name>` sets the Performance Reviewer field.
* `git-tfs-force: <reason>` will force the checkin, overriding TFS checkin policies with the given reason.
