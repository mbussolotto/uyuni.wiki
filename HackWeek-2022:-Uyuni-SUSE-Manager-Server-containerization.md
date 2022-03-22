
![logo-k3s-uyuni](https://user-images.githubusercontent.com/250541/159484715-a90579fb-5ad7-4ce1-968e-bf354d5d393b.svg)


## Logistics
* **This is the right place to record progress and plans**
* Slack for discussions
* [Official HackWeek page](https://hackweek.suse.com/projects/uyuni-slash-suse-manager-containerization-project) for announcements

## Objectives
1. have a lot of fun!
2. learn about Kubernetes (specifically [k3s](https://k3s.io/))
3. learn about [Helm](https://helm.sh/)
4. learn about roadblocks in delivering Uyuni as containers

## Conventions
 * all development happens on the Uyuni `server-containers` branch
 * all new files are to be added in the `containers/` directory
 * we use Dockerfiles (built with `docker build` or `buildah`), locally for now
 * we explicitly do not care about traditional clients at least for now

## Current plans
1. create a "fat" container with everything needed for a Server
  - :green_circle: start from https://gitlab.suse.de/mbologna/sumadocker/-/tree/saltcontainer
    - uyuni server is starting. Instructions on how to deploy in podman are in: https://github.com/uyuni-project/uyuni/tree/containers/containers/srv/uyuni-container
    - An initial attempt to deploy to a k3s cluster are in the file `uyuni.yaml`
  - :white_circle: find out which directories need to be mounted externally. Starting point: [HA paper](https://confluence.suse.com/download/attachments/553582603/SUSE_Manager_HA_Whitepaper.pdf?api=v2)
  - :green_circle: add a startup (Python?) script
  - :white_circle: test until it breaks!

2. try to slim down the Server container
  - :white_circle: carve PostgreSQL out. Try Postgres-in-containers or outside of them
  - :white_circle: disable Cobbler. What needs to be done in order to make Cobbler "optional"?
  - :white_circle: disable or remove the traditional stack

3. other research
 - :white_circle: we will need a solution about commandline tools. Would it be possible to [create a UI around them like Rancher does](https://users.suse.com/~smoioli/HackWeek-20/commandline_tool_idea.gif)?

## What did we learn?
 -

## Ongoing Questions
 - 

## Open Questions
 - does it make sense to send traceback emails?