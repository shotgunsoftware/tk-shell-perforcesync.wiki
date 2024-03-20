Welcome to the release notes for this App. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.2.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking

# v0.1.5
Fixed core v0.15 compatibility issue

# v0.1.4
Ticker message is now only output when running with debug enabled!

# v0.1.3
Fixed minor bug with some fallback code to handle a legacy Shotgun field issue

# v0.1.2
Added additional debug output and error checking

# v0.1.1
Updated documentation

# v0.1.0
Several minor improvements:

*Details:*
- Added sg_workspace as a required field & updated to use the new published_files field on the Revision entity
- App no longer requires/uses Perforce workspace for user
- Updated to use new framework versioning syntax
- Removed some old code

# v0.0.7
Review data for publishes is now handled correctly

# v0.0.6
Dependencies are now handled correctly

# v0.0.5
Various improvements and fixes

*Details:*
- commands can now take Perforce user and password as arguments
- Creation of changes is now atomic so that multiple daemons can be run at the same time
- Deletions are no longer synced to Shotgun
- a url is now used to store the published file depot path in Shotgun
- Lots of other fixes!

# v0.0.4
Updated to require latest version of the Perforce framework

# v0.0.3
Minor fixes and improvements

# v0.0.2
Publish data is now loaded using framework prior to registering publishes

# v0.0.1
Initial Release
























