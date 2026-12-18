<img align="right" width="250" height="47" src="media/Gematik_Logo_Flag.png"/> <br/> 

# Release notes FHIR Package Initializer

## Release 2.0.0
- multiplatform support added

## Release 1.4.1
- set default PACKAGE_VERSIONS in LOCAL_RUNTIME_PACKAGE

## Release 1.4.0
- added support for using a local `.tgz` archive as root package via `LOCAL_RUNTIME_PACKAGE`, bypassing the registry download

## Release 1.3.3
- upgraded base image to gematik1/osadl-alpine-openjdk25-jre:1.1.4

## Release 1.3.2
- upgraded base image to gematik1/osadl-alpine-openjdk25-jre:1.1.2

## Release 1.3.1
- upgraded base image to gematik1/osadl-alpine-openjdk25-jre:1.1.1 

## Release 1.3.0
- added vex documents to repository
- added support for loading of additional FHIR packages not present in the dependency tree of the main FHIR package.
- allowed import of resource files with duplicate names, duplicates are suffixed automatically
- upgraded base image to gematik1/osadl-alpine-openjdk25-jre:1.0.8

## Release 1.2.0
- Added support for dependency loading

## Release 1.1.10
- Upgraded base image to gematik1/osadl-alpine-openjdk25-jre:1.0.7

## Release 1.1.9
- upgraded base image to gematik1/osadl-alpine-openjdk25-jre:1.0.6

## Release 1.1.8
- upgraded base image to gematik1/osadl-alpine-openjdk25-jre:1.0.5

## Release 1.1.7
- added pass-through mode: not providing PACKAGE_NAME skips FHIR package initialization 

## Release 1.1.6
- Updated Readme

## Release 1.1.5
- removed FEATURE_FLAG_PACKAGE_REGISTRY_ENABLED: packages are always loaded and initialized
- Upgraded OSADL base image to osadl-alpine-openjdk25-jre:1.0.4

## Release 1.1.4
- Upgraded OSADL base image to osadl-alpine-openjdk25-jre:1.0.3

## Release 1.1.3
- Fixed Docker Hub release pipeline

## Release 1.1.2
- Fixed Docker Hub release pipeline to upload security artifacts again

## Release 1.1.1
- Upgraded OSADL base image to osadl-alpine-openjdk25-jre:1.0.2

## Release 1.1.0
- Upgraded base-image to OSADL with java 25

## Release 1.0.9
- Improved GitHub publish release workflow
- Upgraded OSADL base image to 1.0.6

## Release 1.0.7
- Added GitHub publish release workflow

## Release 1.0.6
- Reduced wait times for istio-proxy

## Release 1.0.5
- Switched to parallel processing for downloading, extracting, and organizing FHIR package files.
- Upgraded OSADL base image to 1.0.5

## Release 1.0.4
- Fixed release pipeline parameter name of default branch
- Upgraded OSADL base image
- Changed names of environment variables:
  - REGISTRY_URL -> CONFIG_OPTION_PACKAGE_REGISTRY_URL
  - REGISTRY_PORT -> CONFIG_OPTION_PACKAGE_REGISTRY_PORT

## Release 1.0.3
- Removed wget and tar from Dockerfile
- Fixed parameter TARGET_DIR not being applied correctly

## Release 1.0.2

- Initial Release
- Operating modes: Kubernetes initContainer, Docker base image