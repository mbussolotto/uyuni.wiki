# Uyuni server

This page contains an architectural diagram of the major components of the Uyuni server. It also shows how each component interacts with each other.

For each container, we show the open port for the outside. In the case of the monolithic container we also represent the internal ports, since some services communicate without the need to go outside.

We represent each component's needs for database access and file system access. In this diagram, we don't specify which volumes each component needs, since it would be to a lower level (different components need some folders). A specific diagram will be developed for volumes usage.



[![2024_09_10_Uyuni Architecture - Server](https://github.com/user-attachments/assets/d847d6f8-cd1b-42ac-b18a-d0db356644e6)](https://github.com/user-attachments/assets/d847d6f8-cd1b-42ac-b18a-d0db356644e6)

# Uyuni proxy

[![2024_12_02_Containerized-Proxy](https://github.com/user-attachments/assets/0ad0c71e-2320-4b52-9ec0-bbc9ca445956)](https://github.com/user-attachments/assets/0ad0c71e-2320-4b52-9ec0-bbc9ca445956)
