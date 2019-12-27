# Overview
[GitLab](http://gitlab.org/) is a Git web frontend designed to be similar to GitHub and other social coding sites.  It's written entirely in Ruby and has a new release monthly.  It also supports a literally huge volume of features from code check-in, key management, project management, and so forth.

# Installation

All the most up-to-date documentation on installation types is located here: [https://about.gitlab.com/install/index.html](https://about.gitlab.com/install/index.html).

# GitLab CI/CD

GitLab's Continuous Integration / Continuous Delivery mechanism is a complete, flexible, and powerful CICD solution.

## Configuration

* Environment variables can be used to supply credentials into GitLab CI jobs dynamically. Simply supply in the configuration interface.
  *  Google Cloud credentials: `cat your-gcp-account-credentials.json | base64 -w0`, insert that output into the variable for reading.

# Troubleshooting

* In version 6.2.x of GitLab if you're configuring via LDAP the first time a user logs in to the system it will send the user a "confirmation e-mail." Unfortunately this is broken as A)the user does not need to confirm their account in the first place and B)the link in it is bogus.  There is no way to disable this e-mail so you'll have to simply notify the users to ignore it.  Supposedly a fix will be coming in later versions.
*  In version 6.2.x of GitLab when a user is added to a project a bogus e-mail goes out with a dysfunctional link to the group.  The user can safely ignore the e-mail and simply navigate to it using GitLab's native web interface.
* The */home/git/.ssh/authorized_keys* file is __automatically managed__ by GitLab.  Generally do NOT touch it.