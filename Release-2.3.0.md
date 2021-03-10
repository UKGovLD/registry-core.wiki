Version 2.3.0 is a minor release of registry-core containing technical changes for plugin developers.

The packaging of the registry Maven project has been changed to support extensions to the registry-core WAR package,
as well as plugins depending on the registry-core library.
The WAR artifact is published with the classifier `war`, while the library artifact is published with the classifier `classes`.
Either or both artifacts can be used as dependencies in other Maven projects.

### Acknowledgments

This release was supported and funded by French geological survey – [BRGM](https://www.brgm.eu/) and the French environmental information systems research center – INSIDE.