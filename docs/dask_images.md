# Dask images

[Dask](https://www.dask.org/) is the library used by RS-Python for the parallel computing of the resource-intensive
tasks: the staging tasks and the DPR processors. Each kind of task needs a Docker image that contains its code and
dependencies, with a Dask version compatible with them. This page describes these images.

## Python and Dask versions

A Dask client (Jupyter kernel, rs-server-staging, EOPF driver) must use **the same Python and Dask versions** as
the Dask cluster it connects to. As the processors don't all use the same versions (they depend on the version of
[EOPF CPM](https://cpm.pages.eopf.copernicus.eu/eopf-cpm/main/index.html) they use), several combinations coexist.
They are listed in [`docker/scripts/dask-cluster-versions.yml`](https://github.com/RS-PYTHON/rs-workflow-env/blob/develop/docker/scripts/dask-cluster-versions.yml),
which is the reference used to build:

- the Dask base images,
- one Jupyter kernel per combination in the JupyterHub image, so a notebook can connect to any Dask cluster,
- one rs-dpr-service image per combination (`rs-dpr-service_py<python>-<dask>`), see
  [DPR processors](https://github.com/RS-PYTHON/rs-dpr-service/blob/develop/docs/doc/index.md#deployment).

rs-dpr-service launches processor drivers in dedicated Kubernetes Jobs, not as Dask worker tasks. The Job uses
the selected cluster's configured image, so its driver gets the processor's environment. Version-specific service
images remain relevant to dynamic tasktable retrieval, which still connects to workers through a Dask client;
the migration does not yet remove all service/processor version coupling.

## Cluster mode and local mode

In **cluster mode**, a central Dask Gateway server is deployed by rs-workflow-env with its Helm chart. It creates the
Dask clusters on demand: each cluster (a scheduler and its workers) is created from a Docker image. These images only
need the Dask client libraries and the code to run. Their name ends with `k8s`, e.g. `ghcr.io/rs-python/dask/l0/k8s`,
and they only work in cluster mode.

![Dask architecture on a cluster](images/dask_cluster_example.png "Dask architecture on a cluster")

The screenshot above shows the Dask Gateway server (1), deployed once and maintained by the administrators, and two
Dask clusters (2) created from Docker images such as `ghcr.io/rs-python/dask/l0/k8s`. The clusters are created,
scaled and removed on demand.

In **local mode** ([Docker Compose](https://github.com/RS-PYTHON/rs-demo/blob/develop/docs/local-mode.md)), there is no
Helm chart and no central Dask Gateway: each Dask image also contains the `dask-gateway-server` library and runs its
own Dask Gateway server, as a single container. Their name ends with `local`, e.g. `ghcr.io/rs-python/dask/l0/local`.
They are used for development only.

![Dask architecture in local mode](images/dask_local_example.png "Dask architecture in local mode")

## Base images

The Dask images are built in two steps: first the base images, then the processor and staging images from the base
images. The base images contain [Dask](https://www.dask.org/), [distributed](https://distributed.dask.org/) and
[Dask Gateway](https://gateway.dask.org/) (plus `dask-gateway-server` for the local mode). They are built for each
target (`k8s` or `local`) and each Python and Dask version, with the tag `<target>-py<python version>-<dask version>`,
e.g. `ghcr.io/rs-python/dask/dask-gateway:k8s-py3.13.16-2026.3.0`.

The files to build them are in the [`docker/base`](https://github.com/RS-PYTHON/rs-workflow-env/tree/develop/docker/base)
folder: Dockerfiles for the Dask (`Dockerfile.dask.k8s`, `Dockerfile.dask.local`), Jupyter and Python base images, and
the `build-base-images.sh` script. They are built by the CI of rs-workflow-env.

### Standalone processor and conversion runners

Both Dask base images include `rs_dpr_service.runner.eopf_runner` and the shared runtime, settings, logging and
OpenTelemetry helpers it imports. Only this subset of rs-dpr-service is copied into `/opt/eopf-runner`, made
importable through a site-packages `.pth` file; the REST service and its database dependencies are not installed.
The build resolves the upstream Gateway `.in` requirements, explicit Dask/Gateway versions, dashboard dependencies
and the runner's `runner_requirements.txt` together with `pip-compile`, using the target Python image. It generates
one lock file per target (`requirements-k8s.txt` or `requirements-local.txt`) in the Gateway build context.
The Dockerfile installs only that lock file, retains it as `/opt/requirements-dask.txt` and runs `pip check`.
The build checks that the runner can be imported without EOPF, which is installed later in the processor image.

Do not merge independently generated lock files or edit their transitive pins with `sed`: packages such as
`s3fs`/`fsspec` and `aiobotocore`/`botocore`/`python-dateutil` must be resolved together. Regenerate the whole image's
lock when upgrading a component. Truly incompatible direct constraints still require a compatible component
version; the build must fail rather than bypass dependency checks. Archive the generated locks for releases.
Derived processor images add dependencies later and must also be validated with `pip check` and a processing test.

By default the build fetches the `develop` branch of rs-dpr-service and logs its resolved commit. For a reproducible
release, set `RSPY_RUNNER_REF` to a commit or immutable tag containing the runner. To test uncommitted changes,
use a local checkout instead:

```shell
RSPY_RUNNER_SOURCE=/absolute/path/to/rs-dpr-service \
    ./docker/base/build-base-images.sh --target dask

RSPY_RUNNER_REF=<commit-or-tag> ./docker/base/build-base-images.sh --target dask
```

For manual Dask builds (`dask` or `all`), `build-base-images.yml` selects the same branch name in rs-dpr-service
as the workflow's source branch if it exists, otherwise `develop`. Automatic Python/Prefect-only builds do not need a runner reference.

Changing the runner requires rebuilding the base images, then the derived processor images (including the mockup
images built by rs-testmeans). A change in rs-dpr-service alone does not trigger those rebuilds automatically.
In a rebuilt processor image, the driver Job can use `python -m rs_dpr_service.runner.eopf_runner`; see the
[runner environment contract](https://github.com/RS-PYTHON/rs-dpr-service/blob/develop/docs/doc/index.md#standalone-driver).

The same base also packages `rs_dpr_service.runner.conversion_runner`, `safe_to_zarr`,
`s1_slc_s1ard_format`. SAFE to Zarr conversions use this entrypoint in
a dedicated Job built from the CPM image, not a task submitted to a Gateway worker. Computation stays local
to the Job, with one Dask thread by default. Both `cpm3/local` and `cpm3/k8s` must be rebuilt from the updated
base before upgrading rs-dpr-service; recreate/select the Gateway cluster with the new image because its
`options["image"]` selects the conversion image. Gateway workers do not need to be scaled up for conversions.
The existing Job template, S3 Secret and RBAC are reused; temporary disk must hold the staged SAFE and Zarr.
See the [conversion contract](https://github.com/RS-PYTHON/rs-dpr-service/blob/develop/docs/doc/index.md#safe-to-zarr-conversion)
for runner inputs, result transport, resource sizing and cancellation.

## Processor images

The images of the DPR processors are built from the base images by the
[`docker/eopf/build_dask_eopf.py`](https://github.com/RS-PYTHON/rs-workflow-env/blob/develop/docker/eopf/build_dask_eopf.py)
script, run by the CI of rs-workflow-env, that defines the Python and Dask versions of each image. For each processor,
two deployment variants are built:

| Image | Usage |
|---|---|
| `ghcr.io/rs-python/dask/<processor>/k8s` | Cluster mode. |
| `ghcr.io/rs-python/dask/<processor>/local` | Local mode. |

### Debug a processor locally

Both variants can run a manual debug session; no separate `localcluster` image containing rs-dpr-service is
required. Follow
[Debug a processor locally](https://github.com/RS-PYTHON/rs-documentation/blob/develop/docs/developers/debug-processor.md)
to mount your processor checkout, prepare a copied payload and launch EOPF directly under VS Code with a
single-process Dask `LocalCluster`. Pure Python source changes do not require rebuilding the image; dependency
or native-extension changes do.

The base images also package `rs_dpr_service.dask.storage_access_check`: the driver runs storage checks locally
and submits them to Gateway workers before launching EOPF. Rebuild the base and processor images together when
updating this helper so both sides can import it.

### Processor dependencies

The images are available for the Level-0 processors (`l0`), the Sentinel-1 ARD processor (`s1ard`), the Sentinel-3
OLCI processors (`s3olci`), and generic images with the EOPF CPM major versions (`cpm2`, `cpm3`). The processors and
their dependencies are installed from the `requirements-dask-<processor>.txt` files (and optional
`system-requirements-*` and `post-install-*` files) of the
[`docker/eopf/resources`](https://github.com/RS-PYTHON/rs-workflow-env/tree/develop/docker/eopf/resources) folder.

The `cpm3` image, the CPM Jupyter image and the `dpr` Jupyter kernels contain CPM 3.1.0rc4 and eopf-safe 1.0.0rc1
(the SAFE readers and the SAFE to Zarr conversion, moved out of CPM since 3.1). CPM 3.1.0rc4 is not published as a
package (and its tag still declares version 3.1.0rc3), so it is installed from its git tag. The `l0`, `s1ard` and
`s3olci` processors are installed from the `rspy` branches of their forks in the
[refsystem](https://gitlab.eopf.copernicus.eu/refsystem) GitLab group, which run with the same versions.

Before the push, the CI runs the
[`docker/eopf/checks/check_imports.py`](https://github.com/RS-PYTHON/rs-workflow-env/blob/develop/docker/eopf/checks/check_imports.py)
script in the image. It imports the processing units of the processor, the EOPF readers it declares and the
OpenTelemetry instrumentation of eopf, to detect e.g. a missing dependency or system library, or an incompatible CPM
version. To run it on a local image:
`docker run --rm -i --entrypoint python --workdir /tmp <image> - <processor> < check_imports.py`.

The image of the mockup processor (`ghcr.io/rs-python/dask/mockup/<target>`) is built by
[rs-testmeans](https://github.com/RS-PYTHON/rs-testmeans).

### Confidential processors

The CRISTAL L0 processor (`cristal-l0`) is confidential: it is installed from the package registries of the GMV GitLab,
and its images are pushed only to the OVH private registry (Harbor), never to the GitHub registry, as
`<OVH registry>/cristal/dask/cristal-l0/<k8s|local>`. The private Harbor project `cristal`
is created by the CI if it does not exist. Before the push, the CI checks that the CRISTAL L0 processor can be imported
in the image, to detect e.g. a missing system library.

They are built by the
[`build-cristal-l0.yml`](https://github.com/RS-PYTHON/rs-workflow-env/blob/develop/.github/workflows/build-cristal-l0.yml)
workflow, with the following GitHub secrets of rs-workflow-env:

| Secret | Value |
|---|---|
| `GMV_GITLAB_URL` | URL of the GMV GitLab, e.g. `https://gitlab.example.com`. |
| `GMV_GITLAB_TOKEN` | GMV GitLab access token (personal or group) with the `read_api` scope on the CRISTAL L0 project, to download its Python packages. |
| `CRISTAL_L0_PROJECT_ID` | Numeric ID of the CRISTAL L0 project in the GMV GitLab (packages `cri-l0-dp`, its `cri_common` dependency and `cadu_processor`), e.g. `123`: see "Project ID" in the project overview page or in Settings > General. |
| `GMV_GITLAB_IP` | Optional: IP address of the GMV GitLab, while its domain name is not in the DNS. The build then adds the GitLab host name to `/etc/hosts` and pip does not verify the GitLab certificate. Remove this secret once the GMV DNS is available. |
| `OVH_REGISTRY_URL` | URL of the OVH registry: the `registry-url` output of the rs-infra-core `registry` Terraform. |
| `OVH_REGISTRY_USERNAME` | User of the OVH registry: the `user` output of the same Terraform. |
| `OVH_REGISTRY_PASSWORD` | Password of the OVH registry: the `password` output of the same Terraform. |

These values, and the host names derived from them, are masked in the logs. The Trivy scan results are not uploaded
to the GitHub Security tab: use the Harbor scanner of the OVH registry.

To build the image manually, set the `GMV_GITLAB_URL`, `GMV_GITLAB_TOKEN` and `CRISTAL_L0_PROJECT_ID`
environment variables (and `GMV_GITLAB_IP` if needed), and the private registry with `--registry`:

```shell
./docker/eopf/build_dask_eopf.py cristal-l0 -t <EOPF GitLab token> --registry <OVH registry host>/cristal --push
```

## Staging images

The staging images, `ghcr.io/rs-python/dask/staging/k8s` and `ghcr.io/rs-python/dask/staging/local`, are built from
the base images by the CI of [rs-server](https://github.com/RS-PYTHON/rs-server), with the
[`Dockerfile.dask-staging`](https://github.com/RS-PYTHON/rs-server/blob/develop/services/staging/.github/Dockerfile.dask-staging)
file. They contain the `rs_server_staging` and `rs_server_common` packages. See
[Staging internals](https://github.com/RS-PYTHON/rs-server/blob/develop/docs/doc/dev/staging-internals.md).

## Jupyter environments

As a notebook must use the same Python and Dask versions as the Dask cluster it connects to, the Jupyter image
contains one virtual environment (and Jupyter kernel) per combination of `dask-cluster-versions.yml`. The rs-demo
helpers that create Dask clusters (`notebooks/resources/dask_clusters`) run in the right environment, as a
sub-process if needed (see [Add and delete Dask clusters](dask-clusters.md)).
