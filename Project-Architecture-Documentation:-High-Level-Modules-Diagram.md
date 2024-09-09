This page contains an architectural diagram of the major components of the SUSE Manager server. It also shows how each component interacts with each other.

For each container, we show the open port for the outside. In the case of the monolithic container we also represent the internal ports, since some services communicate without the need to go outside.

We represent each component's needs for database access and file system access. In this diagram, we don't specify which volumes each component needs, since it would be to a lower level (different components need some folders). A specific diagram will be developed for volumes usage.


[![2024_09_09_Uyuni Architecture - Server](https://github.com/user-attachments/assets/f0ad65ed-0182-40c5-80f8-ddb80e8aa7a3)](https://github.com/user-attachments/assets/f0ad65ed-0182-40c5-80f8-ddb80e8aa7a3)
