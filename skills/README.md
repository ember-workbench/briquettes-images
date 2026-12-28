# Briquettes Skills

A library of skills for software development and technical investigation.

The library is available as a single OCI image. Each Agent selects the skills it needs in its configuration. The image contains the instruction files, references, scripts, and applicable licenses for each skill.

## Find a skill

Browse the [skill library](skills/) or see the examples below.

| Area | Example skills |
| --- | --- |
| [Go](skills/go/) | [Code style](skills/go/golang-code-style/SKILL.md), [testing](skills/go/golang-testing/SKILL.md), [concurrency](skills/go/golang-concurrency/SKILL.md) |

## Use with kagent

1. Get the image digest from a published image in GitHub Container Registry.
2. Add the skills to the `spec.skills` list in your AgentTemplate.
3. Apply the AgentTemplate to your kagent installation.

For example, replace `<digest>` with the published SHA-256 digest.

```yaml
spec:
  skills:
    - name: golang-testing
      source:
        oci: ghcr.io/ember-workbench/briquettes-skills@sha256:<digest>
        path: go/golang-testing
    - name: golang-code-style
      source:
        oci: ghcr.io/ember-workbench/briquettes-skills@sha256:<digest>
        path: go/golang-code-style
```

Set `source.path` to the skill directory relative to the OCI image root.
Include `go/` in the path for Go skills. Each path selects one directory that contains `SKILL.md`.
See the [kagent skills documentation](https://kagent.dev/docs/kagent/1.x/skills-and-mcp/skills/).

## Build and publish

To build the image locally, install Docker and run this command from the repository root.

```sh
docker build -t briquettes-skills:local skills
```

The [GitHub Actions workflow](../.github/workflows/images.yml) publishes the image when files in this directory change on `main`.
The new version sequence starts at `0.0.1`. The patch number counts commits that change this directory on the first-parent history of `main`.
A retry for the same revision uses the same version.

Get the image digest from the workflow summary for kagent configuration.
If the GHCR package already exists, give GitHub Actions in `ember-workbench/briquettes-images` write access to the package.

## Add or update a skill

1. Create a directory with the skill name under `skills/`, or under `skills/go/` for Go.
2. Add the `SKILL.md` file with matching `name` metadata.
3. Add the supporting files and applicable license.
4. Record the source of vendored content in [SOURCES.md](SOURCES.md).
5. Build the image to check that the package is complete.

For writing and repository rules, see [AGENTS.md](AGENTS.md).

## Sources and licenses

The library includes original skills and vendored skills from several upstream projects. See [SOURCES.md](SOURCES.md) for source revisions and license information.
