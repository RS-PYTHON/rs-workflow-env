# Dask images

[Dask](https://www.dask.org/) is the library used by RS-Python for the parallel computing of the resource-intensive
tasks: the staging tasks and the DPR processors. Each kind of task needs a Docker image that contains its code and
dependencies, with a Dask version compatible with them. This page describes these images.

## Python and Dask versions

A Dask client (Jupyter kernel, rs-server-staging, rs-dpr-service) must use **the same Python and Dask versions** as
the Dask cluster it connects to. Currently, the staging and all the processors use the same combination (Python
3.13.16 and Dask 2026.7.1, with [EOPF CPM](https://cpm.pages.eopf.copernicus.eu/eopf-cpm/main/index.html) 3), but the
design supports several combinations coexisting, as the processors depend on the version of EOPF CPM they use.
The combinations are listed in [`docker/scripts/dask-cluster-versions.yml`](https://github.com/RS-PYTHON/rs-workflow-env/blob/develop/docker/scripts/dask-cluster-versions.yml),
which is the reference used to build:

- the Dask base images,
- one Jupyter kernel per combination in the JupyterHub image, so a notebook can connect to the Dask clusters,
- one rs-dpr-service image per combination (`rs-dpr-service_py<python>-<dask>`), see
  [DPR processors](https://github.com/RS-PYTHON/rs-dpr-service/blob/develop/docs/doc/index.md#deployment).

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
e.g. `ghcr.io/rs-python/dask/dask-gateway:k8s-py3.13.16-2026.7.1`.

The files to build them are in the [`docker/base`](https://github.com/RS-PYTHON/rs-workflow-env/tree/develop/docker/base)
folder: Dockerfiles for the Dask (`Dockerfile.dask.k8s`, `Dockerfile.dask.local`), Jupyter and Python base images, and
the `build-base-images.sh` script. They are built by the CI of rs-workflow-env.

## Processor images

The images of the DPR processors are built from the base images by the
[`docker/eopf/build_dask_eopf.py`](https://github.com/RS-PYTHON/rs-workflow-env/blob/develop/docker/eopf/build_dask_eopf.py)
script, run by the CI of rs-workflow-env, that defines the Python and Dask versions of each image. For each processor,
three images are built:

| Image | Usage |
|---|---|
| `ghcr.io/rs-python/dask/<processor>/k8s` | Cluster mode. |
| `ghcr.io/rs-python/dask/<processor>/local` | Local mode. |
| `ghcr.io/rs-python/dask/<processor>/localcluster` | Debugging in local mode: rs-dpr-service and the processor in the same image, run with a Dask `LocalCluster` (see the [experimental configurations](https://github.com/RS-PYTHON/rs-dpr-service/blob/develop/docs/doc/index.md#experimental-configurations)). |

The images are available for the Level-0 processors (`l0`), the Sentinel-1 ARD processor (`s1ard`), the Sentinel-3
OLCI processors (`s3olci`), and a generic image with EOPF CPM 3 (`cpm3`). The EOPF CPM 2 images (`cpm2`) are no longer
built. The processors and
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
`<OVH registry>/cristal/dask/cristal-l0/<k8s|local>` (no `localcluster` image). The private Harbor project `cristal`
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
