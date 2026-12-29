# Trivy Premium in GitHub Actions: examples

Three ways to scan a container image with Aqua Security's Trivy Premium from a
GitHub Actions workflow. Each workflow builds the image from the `Dockerfile`,
scans it, and registers it in Aqua if it complies with your assurance policies.

| Workflow | How it scans |
| --- | --- |
| [`trivy-action-scan.yml`](.github/workflows/trivy-action-scan.yml) | The [Trivy Premium action](https://github.com/andreazorzetto/trivy-premium-action). It handles the registry login, the scan and the SARIF upload to the Security tab. Start here. |
| [`trivy-docker-scan.yml`](.github/workflows/trivy-docker-scan.yml) | The scanner image, with `docker run` |
| [`trivy-cli-scan.yml`](.github/workflows/trivy-cli-scan.yml) | The scanner binary, downloaded in the job |

The demo image includes dependencies with known vulnerabilities, so the scans
have findings to show. The workflows pass `--checkonly`, which reports an
image that fails your assurance policies without failing the job. Remove the
flag to make the scan block the build, which is what a real pipeline wants.

## Setup

1. **Registry integration.** In Aqua, go to **Workload Protection** →
   **Administration** → **Integrations** → **Image Registries** and note the
   name of your integration. The workflows use `Docker Hub`.
2. **Scanner token.** Go to **Administration** → **Scanner Groups**, create a
   group and copy its token.
3. **GitHub secrets.** Under **Settings** → **Secrets and variables** →
   **Actions**, add:

   | Secret | Value |
   | --- | --- |
   | `AQUA_SERVER` | Your Aqua URL, for example `https://<ENVIRONMENT_ID>.cloud.aquasec.com` |
   | `TOKEN` | The scanner token from step 2 |
   | `AQUAREG_USER` | Username for `registry.aquasec.com` |
   | `AQUAREG_PSWD` | Password for `registry.aquasec.com` |

4. **Workflow variables.** Check the `env:` block at the top of each workflow.
   `IMAGE_REGISTRY_INTEGRATION` must match the integration name from step 1.
   In the Docker and CLI workflows, `SCANNER_VERSION` is a pinned scanner
   release, or `latest-saas` for the newest one.

The workflows run on every push and pull request to `main`.

## More

- [Trivy Premium action](https://github.com/andreazorzetto/trivy-premium-action): all inputs and options
- [Scanner command line reference](https://docs.aquasec.com/saas/image-and-function-scanning/scanning-manually-with-cli/scanner-command-line-interface/)
- [Aqua documentation](https://docs.aquasec.com) and [Aqua support](https://support.aquasec.com)

This repository is a demo, provided as is.
