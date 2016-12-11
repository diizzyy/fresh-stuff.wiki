### Introduction

In addition to http://wiki.openwrt.org/doc/devel/packages this page contains overall contributions guidelines that should be followed for submitting packages.

**Disclaimer**:  
Like the LEDE/OpenWrt open source projects anyone is free to submit a new or maintain an existing unmaintained package, no special commit privilege is needed. You are however required for licensing reasons to submit your **real name** in the sign-off-by comment, failing to comply will result in a rejected request. As a maintainer and/or submitter you're reachable **in a timely manner**, don't submit if you're not going to be available to comment on reviews or requests.

### General guidelines

* Codebase is still maintained by the upstream author(s), no "dead end" forks.  
    If you need additional functionality provided by a fork it should be submitted as a patch.  
    Also, if you do add patches make sure to clearly explain in the commit what the purpose is. 
* Dependencies should also be submitted and/or already be available (your package(s) should compile successfully in the end).  
    Please also test with "Compile with full language support" found under "General Build Settings" set if language support is relevant to your package.

### Obtaining commit access:

Please include your request for commit access in your next pull request or ticket. This will be based upon the history of useful contributions to this repository and/or LEDE/OpenWrt.

#### If you have commit access:

* Do **NOT** use `git push --force.`
* Do **NOT** commit to other maintainer's packages without their consent.
* Use Pull Requests if you are unsure and to suggest changes to other maintainers.

### Submitting (pull requests)

* Have a useful description prefixed with the package name.  
    Example: `foopkg: Add libzot dependency`
* Include Signed-off-by in the comment
    (See <https://dev.openwrt.org/wiki/SubmittingPatches#a10.Signyourwork>)
* Only one commit per package, you may need to squash commits to meet this requirement.

#### Timeouts

If the maintainer does not respond to an update request after two weeks (excluding major public holidays), then that is considered a maintainer timeout, and the update may be made without explicit maintainer approval. If the maintainer does not respond within three months, or if there have been three consecutive timeouts, then that maintainer is considered absent without leave, and can be replaced as the maintainer of the particular port in question.

#### Release Branches:

Branches named "for-XX.YY" (e.g. for-14.07) are release branches.
These branches are built with the respective OpenWrt release and are created during the release stabilisation phase. Please **ONLY** cherry-pick or commit security and bug-fixes to these branches. New packages won't be added and neither major upgrades of packages are accepted.

If you are unsure if your change is suitable, please use a pull request.

### Makefile

Try to keep dependencies at a minimum, many devices have limited flash where 100kbyte or even less could be crucial. If possible try to modularize your package, this will help reducing the size of the overall install and help users to save space on targets with limited flash. Given the above man pages and documentation are also strongly recommended to be omitted.

#### Maintainer and licensing

* Historically, packages for OpenWrt or LEDE used to contain a copyright notice at the top of the Makefile.

    ```
     # Copyright (C) 2007-2010 OpenWrt.org
     # This is free software, licensed under the GNU General Public License v2.
     # See /LICENSE for more information.
    ``` 

     Since contributors likely do not have a formal contract with OpenWrt or LEDE to develop packages, they cannot disclaim their own copyrights and assign them to the project.
     When adding new packages please don't simply copy the statement from another package but add your own in the following form:  
    Example: `# Copyright (c) 2016 Joe Random <joe@example.org>`

* A `PKG_MAINTAINER` definition listing either yourself or another person in the field.  
    Example: `PKG_MAINTAINER:= Joe D. Hacker <jdh@jdhs-email-provider.org>`  
* A `PKG_LICENSE` tag declaring the main license of the package.  
    Example: `PKG_LICENSE:=GPL-2.0+`  
* An optional `PKG_LICENSE_FILES` tag including the filenames of the license-files in the source-package.  
    Example: `PKG_LICENSE_FILES:=COPYING`

    | Full Name | Identifier  |
    |---|:---|
    |Apache License 1.0|Apache-1.0|
    |Apache License 1.1|Apache-1.1|
    |Apache License 2.0|Apache-2.0|
    |Artistic License 1.0|Artistic-1.0|
    |Artistic License 1.0 (Perl)|Artistic-1.0-Perl|
    |Artistic License 1.0 w/clause 8|Artistic-1.0-cl8|
    |Artistic License 2.0|Artistic-2.0|
    |BSD 2-clause "Simplified" License|BSD-2-Clause|
    |BSD 2-clause FreeBSD License|BSD-2-Clause-FreeBSD|
    |BSD 2-clause NetBSD License|BSD-2-Clause-NetBSD|
    |BSD 3-clause "New" or "Revised" License|BSD-3-Clause|
    |BSD 3-clause Clear License|BSD-3-Clause-Clear|
    |BSD 4-clause "Original" or "Old" License|BSD-4-Clause|
    |BSD Protection License|BSD-Protection|
    |BSD with attribution|BSD-3-Clause-Attribution|
    |BSD-4-Clause (University of California-Specific)|BSD-4-Clause-UC|
    |GNU General Public License v1.0 only|GPL-1.0|
    |GNU General Public License v1.0 or later|GPL-1.0+|
    |GNU General Public License v2.0 only|GPL-2.0|
    |GNU General Public License v2.0 or later|GPL-2.0+|
    |GNU General Public License v3.0 only|GPL-3.0|
    |GNU General Public License v3.0 or later|GPL-3.0+|
    |GNU Lesser General Public License v2.1 only|LGPL-2.1|
    |GNU Lesser General Public License v2.1 or later|LGPL-2.1+|
    |GNU Lesser General Public License v3.0 only|LGPL-3.0|
    |GNU Lesser General Public License v3.0 or later|LGPL-3.0+|
    |GNU Library General Public License v2 only|LGPL-2.0|
    |GNU Library General Public License v2 or later|LGPL-2.0+|
    |Fair License|Fair|
    |ISC License|ISC|
    |MIT License|MIT|
    |No Limit Public License|NLPL|
    |OpenSSL License|OpenSSL|
    |X11 License|X11|
    |zlib License|Zlib|

    Complete list can be found at: <http://spdx.org/licenses>

#### Obtaining source code

* **Preferred way:** Using a **non** rolling (auto generated) tarball, HTTPS --> HTTP --> FTP is the preferred order of download protocols.  
    **Always** try to use the smallest tarball available, xz --> bz2 --> gz in that order.  
    **HTTPS:** Make sure it uses proper SSL certificates.  
    Usage of mirror sites is **encouraged**, preferably from different continents. Try to keep it within 3-5 sites in total and always keep official project site itself as a **last resort**.    

* **Last resort:** If there's no tarball and you need to clone a repo you're adviced to use HTTPS or HTTP over the VCS's native protocol.  
    Many LEDE/OpenWrt users are behind corporate firewalls which disallow GIT/SVN etc native traffic. Always use **xz** as preferred format of tarball.

* **File name:** Currently there's no way of renaming tarballs so use your common sense.  
    If provided tarball is named `v.1.3.4.tar.gz` or similar making it indistinguishable it's not suitable as source and you should clone the code instead.
* **Checksums:** Despite the name `PKG_MD5SUM:=`does accept SHA256 checksums and is preferred over MD5 due to increased security.

#### Updating/Modifing a package

The initial `PKG_RELEASE` value shall be set to `1` and incremented with each packaging change that would result in different binaries. If the `PKG_VERSION` is updated, the `PKG_RELEASE` should be set back to `1`.

Some use-case examples and how to deal with `PKG_REVISION`:

* Fixed a typo in the maintainer's mail address -> `PKG_RELEASE` stays unchanged
* Added a `--disable-acl` to the configure arguments -> `PKG_RELEASE` is incremented
* Updated libfoo from version `0.2.1` to `0.2.2` -> `PKG_RELEASE` is reset to `1` and `PKG_VERSION` set to `0.2.2`
