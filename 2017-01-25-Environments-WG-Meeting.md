## Participants
1. TBD

## Use cases

Use cases are broken down by role

### General

### Users

1. [[Use case]]
1. [[Use case]]
1. [[Use case]]
1. ...

### Installers

1. [[Use case]]
1. [[Use case]]
1. [[Use case]]
1. ...

### Developers

1. I create a central Spack install area for both "external" packages E1, E2, E3 and releases of packages that my group develops, G1, G2, G3.  Assume G1 depends on E1, G2 on E2, etc and G3 depends on G2 which depends on G1.

    One developer wants to make changes to G2 while otherwise using packages from the central install area.  He needs to build G2 locally, linking against central G1, E1, E2.  He would like to an executable from the central G3, link against his G2 library without having to rebuild G3.

    Another developer finds a bug in G3 and requires it and E3 to be rebuilt with debug symbols.  Otherwise, she wants to continue to use the central build for the other packages.  She needs to be able to run executables from G3 under GDB so that source code from her copy of G3 and E3 are found and ideally so that source used to build the centrally installed packages can also be found by GDB.

1. [[Use Case]

### Other roles...

## Discussion
