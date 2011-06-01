# Release Cycle

## Start a new release cycle

* Have a look at the [[Roadmap]] and decide on a version number.
* Create a milestone on the issue tracker https://github.com/tpaviot/oce/issues/new
* Create a _meta issue_ for this version and set its milestone.  Have a look at https://github.com/tpaviot/oce/issues/10 for an example.  This _meta issue_ must not be closed before this version is released, otherwise milestone is automatically closed and cannot be reopened.

## During development

* Update the [[Roadmap]]
* Check that all issues with this milestone are fixed
* Stop development at least one week before the due date to focus on fixing bugs
* Tag release candidates and ask on `oce-dev` for tests

## Release

* Update the `NEWS` file.  For instance, run `git log --name-status --reverse OCE-0.3.0..HEAD` to display commits merged since 0.3.0 has been released.
* Add a tag and send a mail to the `oce-dev` mailing list
* Close the _meta issue_; normally all other issues affected on this milestone have already been closed, so this is the last one and this milestone is automatically closed. It cannot be reopened.
