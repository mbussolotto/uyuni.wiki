# Intro

Part [Hack Weeks 22 and 23](https://hackweek.opensuse.org/23/projects/testing-gnu-slash-linux-distributions-on-uyuni)

Two PRs produced:
- https://github.com/uyuni-project/uyuni/pull/6550
- Pending

# What was tested and works

- Onboarding via WebUI, bootstrap script as regular Salt minions, and as Salt SSH minions
- Running Salt Commands as both regular minions and Salt SSH minions
- Installing/Removing/Updating packages (on Tumbleweed it seems the package refresh does not happen automatically after such operations)
- Applying formulas (locale formula). Worked only on Tumbleweed (see below for MicroOS)


