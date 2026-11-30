# JuliaGPU Buildkite

This repository contains resources related to the JuliaGPU Buildkite CI infrastructure:

- a custom Ubuntu-based image that can be based off of another image (e.g.
  CUDA's images);
- Docker Compose templates and systemd service files to tie everything together,
  and give each job a safe and reproducible execution environment.

Many of these features come from the fact that the JuliaGPU CI is intended to be
run on a variety of repositories (and external PRs to those repositories),
whereas Buildkite is typically used within the (trusted) boundaries of a single
organization.

This README documents how to use the JuliaGPU Buildkite CI. For details on the available
agents, or how to add one, see the [agents README](agents/README.md). **Note that this
Buildkite set-up is fairly new, and the set-up may still change. Keep an eye on this README
if anything breaks.**


## Adding a repository

If your Julia package can use a GPU, you may use the JuliaGPU CI infrastructure to run tests
on a system with a GPU. This is **not a general-purpose CI service**, and only intended to
run GPU-related tests of Julia packages. For all other testing, use public infrastructure
(Travis, Github Actions, etc).

### Steps for administrators

Before everything else, the [the Buildkite
app](https://github.com/settings/connections/applications/Iv1.112bf4be3e5ecdeb) needs to be
available for the GitHub organization that hosts your repository. If the organization is not
listed, a user with administrative privileges on both the JuliaLang BuildKite and the GitHub
organization in question should [set that
up](https://buildkite.com/organizations/julialang/repository-providers/new) and make sure
the organization is then listed as a [repository
provider](https://buildkite.com/organizations/julialang/repository-providers). You should
coordinate this on the #gpu channel of the JuliaLang slack, and ping BuildKite admins
(@maleadt, @vchuravy, @DilumAluthge, ...).

Next, a BuildKite admin should set-up a pipeline for your repository:

1. [Create a new pipeline](https://buildkite.com/organizations/julialang/pipelines/new),
   using the package's name.

   a. Under `Git Repository`, select the GitHub organization (if it isn't listed, the
   BuildKite app isn't properly set up) and the repository from the drop-down. Make sure
   check-out uses HTTPS.

   b. Check `Auto-create webhooks`.

   c. Grant permission to the JuliaGPU team.

   d. Select the JuliaGPU cluster.

2. Use the following steps, and click `Save and Close`:

   ```yaml
   steps:
     - label: ":buildkite: Pipeline upload"
       command: buildkite-agent pipeline upload
       branches: "!gh-pages"
       agents:
         queue: upload
   ```

3. Navigate to the Pipeline Settings.

   a. Under general settings, make the pipeline public by clicking the big green button.

   b. Under Builds settings, in the "Build Skipping" section check the options "Skip Intermediate Builds" and "Cancel Intermediate Builds".
      For "Cancel Intermediate Builds", add `!master !main` not to apply the cancellation of intermediate jobs for jobs named `master` or `main`.
      When done, click on the "Save Build Skipping" button.

   c. Under GitHub settings
   
      - leave `Build pull requests from third-party forked repositories` **off**: jobs on these
        agents are not isolated well enough to run arbitrary code from anyone. Fork PRs can be
        built after a maintainer approves them, with
        [buildkite-pr-relay](https://github.com/maleadt/buildkite-pr-relay); its branches
        (`ci/pr-*`) then need to be included in the branch filter below
      - check the box to `Build tags`
      - set the branch filter to `master v*` (and other branches you want to run CI for,
      e.g., `release-*`)

### Steps for developers

Finally, you should create `.buildkite/pipeline.yml` in your repository with the steps to
perform GPU CI. Start from the following template:

```yaml
steps:
  - label: "Julia v1"
    plugins:
      - JuliaCI/julia#v1:
          version: "1"
      - JuliaCI/julia-test#v1: ~
      - JuliaCI/julia-coverage#v1: ~
    agents:
      queue: "cuda"
    if: build.message !~ /\[skip tests\]/
    timeout_in_minutes: 60
```

If you want to perform several tests, or introduce test phases, you may want to add
additional steps. Note that each step is run in a fresh container (as opposed to how
Buildkite normally works), so you need to repeat the set-up that provides Julia (here done
by the `julia` plugin) and/or instantiates your project (done by the `julia-test` plugin).
If you need to send resources across steps, use
[artifacts](https://buildkite.com/docs/pipelines/artifacts).

Coverage is uploaded to Codecov without a token, which Codecov accepts for public
repositories once token authentication is disabled for the organization (see below).



## Secrets

Jobs on these agents get **no secrets**. The agents run code from many repositories, and
the old mechanism (`SECRET_*` variables encrypted with a key shared by all agents) gave
every job that key. Pipelines that still define `SECRET_*` variables get a warning
annotation, and the variables are no longer decrypted.

Do whatever needs a credential in GitHub Actions instead, with the repository's own
secrets or `GITHUB_TOKEN`:

- **Coverage:** in the Codecov settings of your GitHub organization, make token
  authentication optional for public repositories. The `julia-coverage` plugin then
  uploads without a token (JuliaGPU's repositories already work this way). Alternatively, upload the
  coverage files as a Buildkite artifact and send them to Codecov from GitHub Actions.
- **Documentation, benchmarks and other publishing:** build the result on Buildkite and
  upload it as an artifact. A GitHub Actions workflow triggered by the commit status
  Buildkite posts for that step (`on: status`) downloads the artifact with a read-only
  Buildkite token and publishes it. Such a workflow runs from the default branch; it
  should decide from GitHub's data (is the commit on the default branch, tagged, the head
  of a PR from the same repository?) what to publish, and treat the artifact as untrusted
  data. See CUDA.jl's `.github/workflows` for an example.
