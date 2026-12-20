# Flutter Template Change Log

Noted here are the high level changes to the template. Each update
includes a short description, version number, date, and developer.
The version is the git tag an app updates to with `make update`.

See the [README](README.md) for creating an app from the template and
updating an app to a new release.

## 0.8 Installers and Flutter 3.50

+ Snap keys via the secret portal, not password-manager [0.8.19 20261221 gjw]
+ make bump no longer runs make prep, so run prep first [0.8.18 20261221 gjw]
+ Actions on Node.js 24: download-artifact v7, setup-java v5, setup-node v5, create-issue-from-file v6 [0.8.17 20261217 gjw]
+ Skip generated code in the CI unused files check [0.8.16 20261213 gjw]
+ Upload versioned inno exe only for make winget [0.8.15 20261210 gjw]
+ Build with latest Flutter 3.x and actions/checkout v7 [0.8.14 20261208 gjw]
+ Install GTK, X11 and Xi packages for the CI test job [0.8.13 20261206 gjw]
+ Report the Snap Store stable version before an upload [0.8.13 20261201 gjw]
+ Add support/android_secrets.sh for signing secrets [0.8.12 20261130 gjw]
+ Skip protoc code in the CI copyright check [0.8.11 20261130 gjw]
+ Skip generated code in line count and unused check [0.8.10 20261128 gjw]
+ Flutter 3.50.1, Gradle 9.5, AGP 9.3 and Kotlin 2.4 [0.8.9 20261124 gjw]
+ Derive snap, flatpak and deb icon from app_icon_square [0.8.8 20261118 gjw]
+ Take installers from the latest Build Installers run [0.8.8 20261112 gjw]
+ Commit the whole iOS project [0.8.7 20261104 gjw]
+ Take each installer from the bump run's own artifacts [0.8.6 20261103 gjw]
+ Move the Flatpak manifest to installers/flatpak/ [0.8.5 20261102 gjw]
+ Drop make versions from the pre-commit hook [0.8.4 20261101 gjw]
+ Make installers/ARCHIVE before archiving to it [0.8.3 20261101 gjw]
+ Use grep -E rather than the obsolescent egrep [0.8.2 20261101 gjw]
+ Add support/winget.sh for make winget [0.8.1 20261101 gjw]
+ Add INSTALL.md, keep aab and ipa off the server [0.8.0 20261031 gjw]

## 0.7 Reusable workflows

+ Add .githooks [0.7.1 20261030 gjw]
+ Move ci.yaml and installers.yaml into reusable workflows [0.7.0 20261030 gjw]

## 0.1 Initial Copier template

+ Add license.dart and the installers README [0.6.0 20261030 gjw]
+ Template Makefile and update.sh, add install.mk [0.5.0 20261030 gjw]
+ Add the common files, and the kind and android answers [0.4.0 20261030 gjw]
+ Add the deb.sh and Inno Setup templates [0.3.0 20261030 gjw]
+ Add the flatpak manifest, desktop and metainfo templates [0.2.0 20261030 gjw]
+ Initial template with snapcraft.yaml and desktop file [0.1.0 20261030 gjw]
