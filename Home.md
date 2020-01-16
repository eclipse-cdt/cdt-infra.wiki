# Eclipse CDT Infrastructure Home

Welcome to the Eclipse CDT Infrastructure home page.


# CDT What and Where?

The Eclipse CDT is made up of numerous parts, the traditional Eclipse IDE CDT plug-ins, the CDT GDB Debug Adapter, and the CDT VSCode Plug-ins.

The project's sources, Jenkins/CI locations, and primary release download locations are:

- Eclipse IDE CDT plug-ins: 
  - [Contributing, getting started and build instructions](https://git.eclipse.org/c/cdt/org.eclipse.cdt.git/tree/CONTRIBUTING.md)
  - [Git Repo](https://git.eclipse.org/c/cdt/org.eclipse.cdt.git/), [GitHub Mirror](https://github.com/eclipse-cdt/cdt), [Gerrit](https://git.eclipse.org/r/#/admin/projects/cdt/org.eclipse.cdt), [CI](https://ci.eclipse.org/cdt/view/Main/), [Jenkinsfiles](https://github.com/eclipse-cdt/cdt-infra/tree/master/jenkins/pipelines/cdt), [Downloads](https://download.eclipse.org/tools/cdt/releases/), [Wiki](https://wiki.eclipse.org/CDT)
- cdt-gdb-adapter: [GitHub Repo](https://github.com/eclipse-cdt/cdt-gdb-adapter), [CI](https://ci.eclipse.org/cdt/view/npm%20builds/), [Jenkinsfiles](https://github.com/eclipse-cdt/cdt-infra/tree/master/jenkins/pipelines/cdt/npm-builds), [npmjs Downloads](https://www.npmjs.com/package/cdt-gdb-adapter)
- cdt-gdb-vscode: [GitHub Repo](https://github.com/eclipse-cdt/cdt-gdb-vscode), [CI](https://ci.eclipse.org/cdt/view/npm%20builds/), [Jenkinsfiles](https://github.com/eclipse-cdt/cdt-infra/tree/master/jenkins/pipelines/cdt/npm-builds)
- cdt-vscode: [GitHub Repo](https://github.com/eclipse-cdt/cdt-vscode), [CI](https://ci.eclipse.org/cdt/view/npm%20builds/), [Jenkinsfiles](https://github.com/eclipse-cdt/cdt-infra/tree/master/jenkins/pipelines/cdt/npm-builds)

All the projects share a lot of common infrastructure. This infrastructure is made of:

- [Jenkins instance](https://ci.eclipse.org/cdt/)
- [Jenkins configuration as code](https://github.com/eclipse-cbi/jiro/tree/master/instances/tools.cdt) - maintained by Eclipse Webmasters
- [Infrastructure source](https://github.com/eclipse-cdt/cdt-infra/)
    - [Jenkinsfiles for releng](https://github.com/eclipse-cdt/cdt-infra/tree/master/jenkins/pipelines/releng)
- [Docker images on quay.io](https://quay.io/organization/eclipse-cdt)
- [Docker images on quay.io](https://quay.io/organization/eclipse-cdt)
- [projects.eclipse.org Entry](https://projects.eclipse.org/projects/tools.cdt)

# Release procedures

Individual releases (starting in Dec 2019) are recorded as "Endgame" bugs in the cdt-infra repo with [endgame tag](https://github.com/eclipse-cdt/cdt-infra/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3Aendgame). New release end game bugs should start by deriving from the previous one.
