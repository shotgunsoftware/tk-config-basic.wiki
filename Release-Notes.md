> [!IMPORTANT]
> **Outdated information**
> As of 2025, we are no longer using this wiki page to store release notes of the components.
> Instead, we now ship our version with Github releases.
>
> Please go to the [release page](https://github.com/shotgunsoftware/tk-config-basic/releases) of this repository for up-to-date information.
>
> This page is only kept for historical purposes.

---

# Release Notes

**Note:** Releases are tracked as [github releases](https://github.com/shotgunsoftware/tk-config-basic/releases). 

------------

# Historical Release notes

# v1.0.38
**2017-Jun-15**

Includes fixes for various bugs related to browser integration by way of tk-framework-desktopserver.

# v1.0.37
**2017-Jun-15**

Fixes an issue where launched software wouldn't use the current pipeline configuration with the Shotgun Integrations.

# v1.0.36
**2017-Jun-13**

bumps desktop version to v2.2.4

# v1.0.35
**2017-Jun-12**

Updates to 3dsmax basic workflow

# v1.0.34
**2017-Jun-12**

Various quality of life enhancements.

*Details:*

- Various Shotgun Desktop UI fixes
- Visual feedback that an action was launched from launching a custom action from the Loader app.
- Product name comparisons in the various DCC launchers is now case-insensitive.

# v1.0.33
**2017-Jun-07**

Fixes an issue with Chrome 59+ on macOS and 32-bits of Shotgun Desktop on Windows as well a the software scanning logic for Autodesk Flame.

*Details:*

This fixes an issue introduced by Chrome 59+ on macOS with Shotgun Desktop's self-signed certificates. In order to facilitate the recreation of the certificates, a new option has been added to the Shotgun Desktop's user menu.

# v1.0.28
**2017-Jun-06**

Fix for browser integration in the My Tasks page.

# v1.0.27
**2017-Jun-05**

Latest tk-core and desktopserver framework.

*Details:*

This implements what is intended to be a short-term workaround for various issues related to classic SGTK configs paired with the v2 websockets API for browser integration with the Shotgun web app.

# v1.0.26
**2017-Jun-05**

Updated the flame engine to use v1.9.1

# v1.0.25
**2017-Jun-05**

Added launch support for Flame.

# v1.0.24
**2017-June-5**

Fixes issues with the Shotgun Desktop.

*Details:*

- Fixed a regression that introduced unicode environment variables on all platforms.
- Fixes "Python interpreter not found" issues with the Shotgun Desktop when it is not installed at the default location.

# v1.0.22
**2017-May-31**

Small fix when handling an engine init exception when bootstrapping into the Shotgun engine by way of a legacy tk-core.

# v1.0.21
**2017-May-31**

Fixes bugs related to backwards compatibility with older tk-cores when bootstrapping the Shotgun engine during browser integration operations.

# v1.0.20
**2017-May-31**

Fixes an issue with Shotgun web app integration that caused SGTK to become disabled after opening a work file in a DCC launched from the web.

# v1.0.19
**2017-May-29**

Fixes issues with the Shotgun Desktop in offline mode.

# v1.0.18
**2017-May-27**

Bumps photoshop engine to v1.1.5, includes fixes for Photoshop publish workflow save issues.

# v1.0.17
**2017-May-26**

Bumps publish2 to v1.1.14

# v1.0.16
**2017-May-26**

QA fix to use local hiero imports for older Nuke

# v1.0.15
**2017-May-26**

Bumps publish2 to v1.1.3

# v1.0.14
**2017-May-25**

Latest tk-framework-desktopserver. Includes compatibility fixes when dealing with 0.16.x cores.

# v1.0.13
**2017-May-25**

Bumps publish2 to v1.1.12

# v1.0.12
**2017-May-25**

Fixed an issue with the Shotgun Desktop on macOS when refreshing credentials for the browser integration.

# v1.0.11
**2017-May-25**

Fix for wrong app version update

# v1.0.10
**2017-May-25**

Another update to the publisher

# v1.0.9
**2017-May-25**

Includes latest publisher and panel. Includes a minor fix for photoshop publish plugin

# v1.0.8
**2017-May-24**

Updates to the latest tk-framework-desktopserver, which includes a backwards-compatibility fix when dealing with 0.16.x versions of tk-core.

# v1.0.7
**2017-May-24**

Updates to latest tk-core, which includes backwards-compatibility fixes when dealing with projects with tk-core versions older than 0.18.x.

# v1.0.6
**2017-May-23**

Updates to latest tk-framework-desktopserver, which includes backwards-compatibility fixes when dealing with tk-core versions older than 0.18.x.

# v1.0.5
**2017-May-23**

Adds integrity checks to app store downloads.

# v1.0.4
**2017-May-22**

Updates to latest tk-core and tk-framework-desktopserver.

*Details:*

This includes cleaning up of some log messages, support for older tk-cores in the desktop server, and a change to a full bundle_cache download when bootstrapping the Shotgun engine to cache engine commands for desktop integration with the Shotgun web app.

# v1.0.3
**2017-May-18**

Fixes numerous browser integration issues.

# v1.0.2
**2017-May-17**

updated to use core 18.78

# v1.0.1
**2017-May-17**

Minor updates to desktop and publisher.

# v1.0.0
**2017-May-16**

Initial release candidate for basic Shotgun integrations configuration


















