# Building and Installing

Relevant source files

- [.gitmodules](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules)
- [Makefile](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile)
- [app/upgrades/v26/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v26/upgrades.go)
- [dockernet/dockerfiles/Dockerfile.juno](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno)
- [dockernet/dockerfiles/Dockerfile.osmo](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo)
- [dockernet/dockerfiles/Dockerfile.relayer](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer)
- [dockernet/dockerfiles/Dockerfile.stars](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.stars)
- [integration-tests/network/scripts/propose\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/integration-tests/network/scripts/propose_upgrade.sh)
- [integration-tests/network/scripts/upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/integration-tests/network/scripts/upgrade.sh)
- [testutil/localstride/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md)
- [testutil/localstride/state-export/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml)
- [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py)
- [testutil/localstride/state-export/scripts/setup\_node.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/setup_node.sh)
- [testutil/localstride/state-export/scripts/start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh)
- [testutil/localstride/state-export/scripts/submit\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh)
- [testutil/localstride/state-export/scripts/testnetify.py](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py)
- [testutil/localstride/state-export/scripts/update\_peers.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/update_peers.sh)

## Purpose and Scope

This page covers the process of compiling the `strided` binary from source, installing system dependencies, and generating protobuf files. This is the foundational step for developing and running Stride locally.

For information about running a local Stride testnet after building, see [Running LocalStride](/2-2-running-localstride). For multi-chain integration testing, see [Running DockerNet](/2-3-running-dockernet).

## Prerequisites

### Go Installation

Stride requires Go 1.20 or higher. Verify your Go installation:

```
go version
```

The exact Go version used in production can be found in the Dockerfile base images. For example, [dockernet/dockerfiles/Dockerfile.relayer2](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer#L2-L2) shows `golang:1.20-alpine3.16`, and [dockernet/dockerfiles/Dockerfile.osmo1](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L1-L1) shows `golang:1.23-alpine3.21`.

### System Dependencies

**For Linux (Alpine-based):**

- `git`
- `make`
- `gcc`
- `linux-headers`
- `libc-dev`
- `eudev-dev` (for ledger support)

**For macOS:**

- Xcode Command Line Tools
- `gcc` (via Homebrew)

**For Docker-based builds:**

The Docker images automatically install required dependencies as shown in [dockernet/dockerfiles/Dockerfile.relayer8](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer#L8-L8)

**Sources:** [dockernet/dockerfiles/Dockerfile.relayer1-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer#L1-L26) [dockernet/dockerfiles/Dockerfile.osmo1-34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L1-L34) [dockernet/dockerfiles/Dockerfile.juno1-31](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno#L1-L31)

## Cloning the Repository

### Basic Clone

```
git clone https://github.com/moonyandfriends/stride
cd stride
```

### Initializing Submodules

Stride uses git submodules for external chain dependencies (Gaia, Osmosis, Juno, etc.) and testing libraries (BATS). Initialize these with:

```
make sync
```

This executes [Makefile119-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L119-L121):

- `git submodule sync --recursive`
- `git submodule update --init --recursive --depth 1`

### Submodule Structure

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-hs0969bwnyq" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-hs0969bwnyq .edge-thickness-normal{stroke-width:1px}#mermaid-hs0969bwnyq .edge-pattern-solid{stroke-dasharray:0}#mermaid-hs0969bwnyq .marker{fill:#999;stroke:#999}#mermaid-hs0969bwnyq .marker.cross{stroke:#999}#mermaid-hs0969bwnyq .label,#mermaid-hs0969bwnyq svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-hs0969bwnyq svg{font-size:16px}#mermaid-hs0969bwnyq .label{color:#333}#mermaid-hs0969bwnyq .node circle,#mermaid-hs0969bwnyq .node path,#mermaid-hs0969bwnyq .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-hs0969bwnyq .node .label{text-align:center}#mermaid-hs0969bwnyq .flowchart-link{stroke:#999;fill:none}#mermaid-hs0969bwnyq .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-hs0969bwnyq :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-hs0969bwnyq_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hs0969bwnyq_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hs0969bwnyq_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hs0969bwnyq_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hs0969bwnyq_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-hs0969bwnyq_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph1" d="M8 112h599.5v128H8z" class="cluster" data-look="classic"/><path id="subGraph0" d="M627.5 112h1461.938v128H627.5z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_StrideRepo_Relayer_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m925.055 52.165-31.309 5.806c-31.308 5.806-93.926 17.417-125.234 27.39-31.309 9.972-31.309 18.306-31.309 25.972V133" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_Relayer_0" data-points="W3sieCI6OTI1LjA1NDY4NzUsInkiOjUyLjE2NDc5NTM2Mzk5ODU1fSx7IngiOjczNy4yMDMxMjUsInkiOjg3fSx7IngiOjczNy4yMDMxMjUsInkiOjExMn0seyJ4Ijo3MzcuMjAzMTI1LCJ5IjoxMzd9XQ=="/><path id="L_StrideRepo_Gaia_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m970.655 62-7.247 4.167c-7.247 4.166-21.742 12.5-28.989 20.833s-7.247 16.667-7.247 24.333V133" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_Gaia_0" data-points="W3sieCI6OTcwLjY1NTE5ODMxNzMwNzcsInkiOjYyfSx7IngiOjkyNy4xNzE4NzUsInkiOjg3fSx7IngiOjkyNy4xNzE4NzUsInkiOjExMn0seyJ4Ijo5MjcuMTcxODc1LCJ5IjoxMzd9XQ=="/><path id="L_StrideRepo_Juno_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m1064.579 62 7.247 4.167c7.248 4.166 21.742 12.5 28.989 20.833 7.248 8.333 7.248 16.667 7.248 24.333V133" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_Juno_0" data-points="W3sieCI6MTA2NC41NzkxNzY2ODI2OTI0LCJ5Ijo2Mn0seyJ4IjoxMTA4LjA2MjUsInkiOjg3fSx7IngiOjExMDguMDYyNSwieSI6MTEyfSx7IngiOjExMDguMDYyNSwieSI6MTM3fV0="/><path id="L_StrideRepo_Osmosis_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m1110.18 51.41 33.458 5.932c33.458 5.931 100.375 17.795 133.833 27.893 33.459 10.098 33.459 18.432 33.459 26.098V133" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_Osmosis_0" data-points="W3sieCI6MTExMC4xNzk2ODc1LCJ5Ijo1MS40MDk5NzIyOTkxNjg5N30seyJ4IjoxMzEwLjkyOTY4NzUsInkiOjg3fSx7IngiOjEzMTAuOTI5Njg3NSwieSI6MTEyfSx7IngiOjEzMTAuOTI5Njg3NSwieSI6MTM3fV0="/><path id="L_StrideRepo_Evmos_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m1110.18 44.352 70.353 7.108c70.352 7.108 211.058 21.324 281.411 32.599s70.353 19.608 70.353 27.274V133" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_Evmos_0" data-points="W3sieCI6MTExMC4xNzk2ODc1LCJ5Ijo0NC4zNTE5MzMwODk0NTE4NzZ9LHsieCI6MTUzMi4yOTY4NzUsInkiOjg3fSx7IngiOjE1MzIuMjk2ODc1LCJ5IjoxMTJ9LHsieCI6MTUzMi4yOTY4NzUsInkiOjEzN31d"/><path id="L_StrideRepo_Dydx_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m1110.18 41.439 109.152 7.594c109.152 7.593 327.457 22.78 436.609 34.54 109.153 11.76 109.153 20.094 109.153 27.76V133" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_Dydx_0" data-points="W3sieCI6MTExMC4xNzk2ODc1LCJ5Ijo0MS40MzkzMzIzMzY5MjUyOH0seyJ4IjoxNzY1LjA5Mzc1LCJ5Ijo4N30seyJ4IjoxNzY1LjA5Mzc1LCJ5IjoxMTJ9LHsieCI6MTc2NS4wOTM3NSwieSI6MTM3fV0="/><path id="L_StrideRepo_Noble_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m1110.18 39.98 145.653 7.837c145.654 7.836 436.961 23.51 582.615 35.513s145.654 20.337 145.654 28.003V133" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_Noble_0" data-points="W3sieCI6MTExMC4xNzk2ODc1LCJ5IjozOS45ODAxNjMyODUxMDIyNn0seyJ4IjoxOTg0LjEwMTU2MjUsInkiOjg3fSx7IngiOjE5ODQuMTAxNTYyNSwieSI6MTEyfSx7IngiOjE5ODQuMTAxNTYyNSwieSI6MTM3fV0="/><path id="L_StrideRepo_BATSCore_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m925.055 40.294-136.107 7.784c-136.107 7.785-408.32 23.353-544.427 35.304s-136.107 20.285-136.107 29.951V145" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_BATSCore_0" data-points="W3sieCI6OTI1LjA1NDY4NzUsInkiOjQwLjI5MzkyMTUzMTU2MDk1fSx7IngiOjEwOC40MTQwNjI1LCJ5Ijo4N30seyJ4IjoxMDguNDE0MDYyNSwieSI6MTEyfSx7IngiOjEwOC40MTQwNjI1LCJ5IjoxNDl9XQ=="/><path id="L_StrideRepo_BATSAssert_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m925.055 41.666-104.92 7.556c-104.919 7.555-314.757 22.667-419.677 34.389-104.919 11.722-104.919 20.056-104.919 29.722V145" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_BATSAssert_0" data-points="W3sieCI6OTI1LjA1NDY4NzUsInkiOjQxLjY2NTgyOTk2MTI2NjMxfSx7IngiOjI5NS41MzkwNjI1LCJ5Ijo4N30seyJ4IjoyOTUuNTM5MDYyNSwieSI6MTEyfSx7IngiOjI5NS41MzkwNjI1LCJ5IjoxNDl9XQ=="/><path id="L_StrideRepo_BATSSupport_0" marker-end="url(#mermaid-hs0969bwnyq_flowchart-v2-pointEnd)" d="m925.055 44.208-71.697 7.132c-71.697 7.132-215.09 21.396-286.786 32.695-71.697 11.298-71.697 19.632-71.697 29.298V145" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StrideRepo_BATSSupport_0" data-points="W3sieCI6OTI1LjA1NDY4NzUsInkiOjQ0LjIwNzY5MzgwMjIxNDg4NH0seyJ4Ijo0OTQuODc1LCJ5Ijo4N30seyJ4Ijo0OTQuODc1LCJ5IjoxMTJ9LHsieCI6NDk0Ljg3NSwieSI6MTQ5fV0="/></g><g class="nodes"><g id="flowchart-StrideRepo-0" class="node default"><path d="M925.054 8h185.125v54H925.054z" class="basic label-container"/><rect class="label" transform="translate(955.055 23)"/></g><g id="flowchart-Relayer-1" class="node default"><path d="M662.5 137h149.406v78H662.5z" class="basic label-container"/><rect class="label" transform="translate(692.5 152)"/></g><g id="flowchart-Gaia-2" class="node default"><path d="M861.906 137h130.53v78h-130.53z" class="basic label-container"/><rect class="label" transform="translate(891.906 152)"/></g><g id="flowchart-Juno-3" class="node default"><path d="M1042.438 137h131.25v78h-131.25z" class="basic label-container"/><rect class="label" transform="translate(1072.438 152)"/></g><g id="flowchart-Osmosis-4" class="node default"><path d="M1223.688 137h174.484v78h-174.484z" class="basic label-container"/><rect class="label" transform="translate(1253.688 152)"/></g><g id="flowchart-Evmos-5" class="node default"><path d="M1448.172 137h168.25v78h-168.25z" class="basic label-container"/><rect class="label" transform="translate(1478.172 152)"/></g><g id="flowchart-Dydx-6" class="node default"><path d="M1666.422 137h197.344v78h-197.344z" class="basic label-container"/><rect class="label" transform="translate(1696.422 152)"/></g><g id="flowchart-Noble-7" class="node default"><path d="M1913.766 137h140.672v78h-140.672z" class="basic label-container"/><rect class="label" transform="translate(1943.766 152)"/></g><g id="flowchart-BATSCore-8" class="node default"><path d="M43 149h130.828v54H43z" class="basic label-container"/><rect class="label" transform="translate(73 164)"/></g><g id="flowchart-BATSAssert-9" class="node default"><path d="M223.828 149H367.25v54H223.828z" class="basic label-container"/><rect class="label" transform="translate(253.828 164)"/></g><g id="flowchart-BATSSupport-10" class="node default"><path d="M417.25 149H572.5v54H417.25z" class="basic label-container"/><rect class="label" transform="translate(447.25 164)"/></g></g></g></svg>
</div>

**Sources:** [.gitmodules1-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L1-L45)

## Building the Binary

### Standard Build

The primary build target compiles the `strided` binary:

```
make build
```

This executes [Makefile72-75](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L75):

1. Creates `build/` directory
2. Compiles with `go build -mod=readonly` using configured build flags
3. Uses `-trimpath` to remove absolute paths
4. Outputs to `$(BUILDDIR)` (defaults to `./build/`)

### Build Output

After a successful build:

- Binary location: `./build/strided`
- The binary is **not** installed to `$GOPATH/bin` (use `make install` for that)

### Linux Cross-Compilation

To build for Linux from any platform:

```
make build-linux
```

This sets `GOOS=linux GOARCH=amd64` and invokes the standard build target [Makefile77-78](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L77-L78)

**Sources:** [Makefile72-78](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L78)

## Build Configuration

### Build Tags

Build tags control optional features, primarily ledger hardware wallet support.

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-r5gza2le2r" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-r5gza2le2r .edge-thickness-normal{stroke-width:1px}#mermaid-r5gza2le2r .edge-pattern-solid{stroke-dasharray:0}#mermaid-r5gza2le2r .marker{fill:#999;stroke:#999}#mermaid-r5gza2le2r .marker.cross{stroke:#999}#mermaid-r5gza2le2r .label,#mermaid-r5gza2le2r svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-r5gza2le2r svg{font-size:16px}#mermaid-r5gza2le2r .label{color:#333}#mermaid-r5gza2le2r .node circle,#mermaid-r5gza2le2r .node path,#mermaid-r5gza2le2r .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-r5gza2le2r .node .label{text-align:center}#mermaid-r5gza2le2r .flowchart-link{stroke:#999;fill:none}#mermaid-r5gza2le2r :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-r5gza2le2r_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-r5gza2le2r_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-r5gza2le2r_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-r5gza2le2r_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-r5gza2le2r_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-r5gza2le2r_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_Start_AddNetgoTag_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="M226.684 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Start_AddNetgoTag_0" data-points="W3sieCI6MjI2LjY4MzU5Mzc1LCJ5Ijo2Mn0seyJ4IjoyMjYuNjgzNTkzNzUsInkiOjg3fSx7IngiOjIyNi42ODM1OTM3NSwieSI6MTEyfV0="/><path id="L_AddNetgoTag_CheckLedger_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="M226.684 166v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddNetgoTag_CheckLedger_0" data-points="W3sieCI6MjI2LjY4MzU5Mzc1LCJ5IjoxNjZ9LHsieCI6MjI2LjY4MzU5Mzc1LCJ5IjoxOTF9LHsieCI6MjI2LjY4MzU5Mzc1LCJ5IjoyMTZ9XQ=="/><path id="L_CheckLedger_CheckOS_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="m264.527 396.235 6.63 12.474c6.63 12.474 19.891 37.421 26.521 55.395s6.631 28.974 6.631 34.474v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckLedger_CheckOS_0" data-points="W3sieCI6MjY0LjUyNjc2NDEzNjY3MDg2LCJ5IjozOTYuMjM0OTU0NjEzMzI5MTR9LHsieCI6MzA0LjMwODU5Mzc1LCJ5Ijo0NzEuMDc4MTI1fSx7IngiOjMwNC4zMDg1OTM3NSwieSI6NTA4LjA3ODEyNX1d"/><path id="L_CheckLedger_Compile_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="m163.465 370.86-23.045 16.703c-23.045 16.703-69.135 50.109-92.18 77.479s-23.045 48.703-23.045 68.036v739.891c0 19.333 0 36.666 48.857 51.466s146.57 27.067 195.427 33.201l48.857 6.133" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckLedger_Compile_0" data-points="W3sieCI6MTYzLjQ2NTI3ODE2MzE4MTMsInkiOjM3MC44NTk4MDk0MTMxODEyN30seyJ4IjoyNS4xOTUzMTI1LCJ5Ijo0NzEuMDc4MTI1fSx7IngiOjI1LjE5NTMxMjUsInkiOjUzNS4wNzgxMjV9LHsieCI6MjUuMTk1MzEyNSwieSI6NTg3LjA3ODEyNX0seyJ4IjoyNS4xOTUzMTI1LCJ5Ijo2NzYuMDcwMzEyNX0seyJ4IjoyNS4xOTUzMTI1LCJ5Ijo3NzcuMDYyNX0seyJ4IjoyNS4xOTUzMTI1LCJ5Ijo4ODAuMzc1fSx7IngiOjI1LjE5NTMxMjUsInkiOjk4My42ODc1fSx7IngiOjI1LjE5NTMxMjUsInkiOjEwOTcuMzI4MTI1fSx7IngiOjI1LjE5NTMxMjUsInkiOjEyMTAuOTY4NzV9LHsieCI6MjUuMTk1MzEyNSwieSI6MTI3NC45Njg3NX0seyJ4IjoyNS4xOTUzMTI1LCJ5IjoxMzI2Ljk2ODc1fSx7IngiOjMyMi4zMDQ2ODc1LCJ5IjoxMzY0LjI2NzEyNzk3MDU3NzF9XQ=="/><path id="L_CheckOS_Windows_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="M304.309 562.078v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckOS_Windows_0" data-points="W3sieCI6MzA0LjMwODU5Mzc1LCJ5Ijo1NjIuMDc4MTI1fSx7IngiOjMwNC4zMDg1OTM3NSwieSI6NTg3LjA3ODEyNX0seyJ4IjozMDQuMzA4NTkzNzUsInkiOjYxMi4wNzgxMjV9XQ=="/><path id="L_Windows_CheckGCC_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="M263.593 699.347 240.937 712.3c-22.656 12.952-67.968 38.857-90.625 69.029s-22.656 64.609-22.656 99.046 0 68.875 3.276 95.054 9.828 44.099 13.104 53.06l3.275 8.96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Windows_CheckGCC_0" data-points="W3sieCI6MjYzLjU5MzMzMTQ5NDgwNDk0LCJ5Ijo2OTkuMzQ3MjM3NzQ0ODA0OX0seyJ4IjoxMjcuNjU2MjUsInkiOjc3Ny4wNjI1fSx7IngiOjEyNy42NTYyNSwieSI6ODgwLjM3NX0seyJ4IjoxMjcuNjU2MjUsInkiOjk4My42ODc1fSx7IngiOjE0OC42ODQ4NTg2MDA5ODY3LCJ5IjoxMDQxLjIwNTc2NjM5OTAxMzN9XQ=="/><path id="L_Windows_OpenBSD_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="m339.131 705.24 14.29 11.971c14.29 11.97 42.87 35.911 57.16 53.381 14.29 17.471 14.29 28.471 14.29 33.971v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Windows_OpenBSD_0" data-points="W3sieCI6MzM5LjEzMDk1ODM0MzI1MDgsInkiOjcwNS4yNDAxMzU0MDY3NDkyfSx7IngiOjQyNC44NzEwOTM3NSwieSI6Nzc3LjA2MjV9LHsieCI6NDI0Ljg3MTA5Mzc1LCJ5Ijo4MTQuMDYyNX1d"/><path id="L_OpenBSD_Warning_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="m433.054 938.505 1.06 7.53c1.06 7.531 3.18 22.592 4.24 49.062 1.06 26.471 1.06 64.351 1.06 102.231v146.641" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OpenBSD_Warning_0" data-points="W3sieCI6NDMzLjA1MzgzMzM4NDA4NTcsInkiOjkzOC41MDQ3NjAzNjU5MTQzfSx7IngiOjQzOS40MTQwNjI1LCJ5Ijo5ODMuNjg3NX0seyJ4Ijo0MzkuNDE0MDYyNSwieSI6MTA5Ny4zMjgxMjV9LHsieCI6NDM5LjQxNDA2MjUsInkiOjEyMTAuOTY4NzV9LHsieCI6NDM5LjQxNDA2MjUsInkiOjEyNDcuOTY4NzV9XQ=="/><path id="L_Warning_Compile_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="M439.414 1301.969v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Warning_Compile_0" data-points="W3sieCI6NDM5LjQxNDA2MjUsInkiOjEzMDEuOTY4NzV9LHsieCI6NDM5LjQxNDA2MjUsInkiOjEzMjYuOTY4NzV9LHsieCI6NDM5LjQxNDA2MjUsInkiOjEzNTEuOTY4NzV9XQ=="/><path id="L_OpenBSD_CheckGCC_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="m387.293 909.11-16.254 12.429c-16.255 12.43-48.764 37.289-78.052 62.004s-55.354 49.284-68.387 61.569l-13.033 12.285" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OpenBSD_CheckGCC_0" data-points="W3sieCI6Mzg3LjI5MzQ2NzE4MzI3NiwieSI6OTA5LjEwOTg3MzQzMzI3Nn0seyJ4IjoyODkuNzY1NjI1LCJ5Ijo5ODMuNjg3NX0seyJ4IjoyMDguNjU1OTk0NjA0Mzc2NTMsInkiOjEwNjAuMTQwMzY5NjA0Mzc2NX1d"/><path id="L_CheckGCC_AddLedgerTag_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="m232.324 1110.847 77.911 16.687c77.911 16.687 233.733 50.061 311.643 72.248 77.911 22.187 77.911 33.187 77.911 38.687v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckGCC_AddLedgerTag_0" data-points="W3sieCI6MjMyLjMyNDQ1NTY1MTc2MjY2LCJ5IjoxMTEwLjg0NzQxOTM0ODIzNzN9LHsieCI6Njk5Ljc4OTA2MjUsInkiOjEyMTAuOTY4NzV9LHsieCI6Njk5Ljc4OTA2MjUsInkiOjEyNDcuOTY4NzV9XQ=="/><path id="L_AddLedgerTag_Compile_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="M699.789 1301.969v4.166c0 4.167 0 12.5-23.224 21.305s-69.671 18.081-92.895 22.719l-23.224 4.638" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddLedgerTag_Compile_0" data-points="W3sieCI6Njk5Ljc4OTA2MjUsInkiOjEzMDEuOTY4NzV9LHsieCI6Njk5Ljc4OTA2MjUsInkiOjEzMjYuOTY4NzV9LHsieCI6NTU2LjUyMzQzNzUsInkiOjEzNTUuNTgwNjA3ODk3MjYzNX1d"/><path id="L_CheckGCC_Error_0" marker-end="url(#mermaid-r5gza2le2r_flowchart-v2-pointEnd)" d="M169.203 1173.969v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckGCC_Error_0" data-points="W3sieCI6MTY5LjIwMzEyNSwieSI6MTE3My45Njg3NX0seyJ4IjoxNjkuMjAzMTI1LCJ5IjoxMjEwLjk2ODc1fSx7IngiOjE2OS4yMDMxMjUsInkiOjEyNDcuOTY4NzV9XQ=="/></g><g class="nodes"><g id="flowchart-Start-0" class="node default"><path d="M123.825 8h205.719v54h-205.72z" class="basic label-container"/><rect class="label" transform="translate(153.824 23)"/></g><g id="flowchart-CheckLedger-1" class="node default"><path d="M227.184 434.078 336.223 325.04 227.183 216 118.146 325.04z" class="label-container"/><rect class="label" transform="translate(156.645 301.04)"/></g><g id="flowchart-CheckOS-2" class="node default"><path d="M184.059 508.078h240.5v54h-240.5z" class="basic label-container"/><rect class="label" transform="translate(214.059 523.078)"/></g><g id="flowchart-Windows-3" class="node default"><path d="M304.809 740.063 368.8 676.07l-63.992-63.992-63.993 63.992z" class="label-container"/><rect class="label" transform="translate(267.316 664.07)"/></g><g id="flowchart-OpenBSD-4" class="node default"><path d="m425.371 946.688 66.313-66.313-66.313-66.312-66.312 66.312z" class="label-container"/><rect class="label" transform="translate(385.559 868.375)"/></g><g id="flowchart-CheckGCC-5" class="node default"><path d="m169.703 1173.969 76.64-76.64-76.64-76.641-76.64 76.64z" class="label-container"/><rect class="label" transform="translate(119.563 1085.328)"/></g><g id="flowchart-AddLedgerTag-6" class="node default"><path d="M611.86 1247.969h175.858v54H611.86z" class="basic label-container"/><rect class="label" transform="translate(641.86 1262.969)"/></g><g id="flowchart-AddNetgoTag-7" class="node default"><path d="M140.91 112h171.548v54H140.91z" class="basic label-container"/><rect class="label" transform="translate(170.91 127)"/></g><g id="flowchart-Error-8" class="node default"><path d="M71.437 1247.969h195.531v54H71.438z" class="basic label-container"/><rect class="label" transform="translate(101.438 1262.969)"/></g><g id="flowchart-Warning-9" class="node default"><path d="M316.97 1247.969h244.89v54H316.97z" class="basic label-container"/><rect class="label" transform="translate(346.969 1262.969)"/></g><g id="flowchart-Compile-10" class="node default"><path d="M322.305 1351.969h234.22v54h-234.22z" class="basic label-container"/><rect class="label" transform="translate(352.305 1366.969)"/></g></g></g></svg>
</div>

Default tags [Makefile19](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L19-L19):

- `netgo` - Use Go's built-in network stack

Optional tags based on `LEDGER_ENABLED` [Makefile18-41](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L18-L41):

- `ledger` - Enable hardware wallet support (requires gcc)

Override ledger support:

```
LEDGER_ENABLED=false make build
```

### Linker Flags

Version information is embedded at build time via ldflags [Makefile52-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L52-L56):

| Flag | Value | Source |
| --- | --- | --- |
| `version.Name` | `stride` | Hardcoded |
| `version.AppName` | `strided` | Hardcoded |
| `version.Version` | Git tag | `git describe --tags` |
| `version.Commit` | Git commit hash | `git log -1 --format='%H'` |
| `version.BuildTags` | Comma-separated tags | From build\_tags |

Static linking (optional) [Makefile58-60](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L58-L60):

```
LINK_STATICALLY=true make build
```

This adds `-linkmode=external -extldflags "-Wl,-z,muldefs -static"` for fully static binaries.

### Build Flags Summary

The complete `BUILD_FLAGS` variable [Makefile64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L64-L64):

```
BUILD_FLAGS := -tags "$(build_tags)" -ldflags '$(ldflags)'
```

**Sources:** [Makefile17-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L17-L64)

## Installing the Binary

### Install to PATH

To install `strided` to `$GOPATH/bin`:

```
make install
```

This executes [Makefile80-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L80-L81):

```
install: go.sum
	go install $(BUILD_FLAGS) ./cmd/strided
```

The binary is installed to:

- Default: `~/go/bin/strided`
- Custom `$GOPATH`: `$GOPATH/bin/strided`

Ensure `$GOPATH/bin` is in your `PATH`:

```
export PATH=$PATH:$(go env GOPATH)/bin
```

Verify installation:

```
strided version
```

**Sources:** [Makefile80-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L80-L81)

## Protobuf Generation

### When Protobuf Generation is Needed

Regenerate protobuf files when:

- Modifying `.proto` files in `proto/stride/`
- Updating protobuf dependencies
- After pulling changes that modify proto definitions

### Generating Protobuf Files

```
make proto-gen
```

This is part of the `proto-all` meta-target [Makefile184](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L184-L184):

```
proto-all: proto-format proto-lint proto-gen
```

### Protobuf Generation Flow

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-nqxtecyhkb" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-nqxtecyhkb .edge-thickness-normal{stroke-width:1px}#mermaid-nqxtecyhkb .edge-pattern-solid{stroke-dasharray:0}#mermaid-nqxtecyhkb .marker{fill:#999;stroke:#999}#mermaid-nqxtecyhkb .marker.cross{stroke:#999}#mermaid-nqxtecyhkb .label,#mermaid-nqxtecyhkb svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-nqxtecyhkb svg{font-size:16px}#mermaid-nqxtecyhkb .label{color:#333}#mermaid-nqxtecyhkb .node circle,#mermaid-nqxtecyhkb .node path,#mermaid-nqxtecyhkb .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-nqxtecyhkb .node .label{text-align:center}#mermaid-nqxtecyhkb .flowchart-link{stroke:#999;fill:none}#mermaid-nqxtecyhkb :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-nqxtecyhkb_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-nqxtecyhkb_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-nqxtecyhkb_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-nqxtecyhkb_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-nqxtecyhkb_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-nqxtecyhkb_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_ProtoFiles_Docker_0" marker-end="url(#mermaid-nqxtecyhkb_flowchart-v2-pointEnd)" d="M173.891 111h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ProtoFiles_Docker_0" data-points="W3sieCI6MTczLjg5MDYyNSwieSI6MTExfSx7IngiOjE5OC44OTA2MjUsInkiOjExMX0seyJ4IjoyMjMuODkwNjI1LCJ5IjoxMTF9XQ=="/><path id="L_Docker_Script_0" marker-end="url(#mermaid-nqxtecyhkb_flowchart-v2-pointEnd)" d="M483.891 111h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Docker_Script_0" data-points="W3sieCI6NDgzLjg5MDYyNSwieSI6MTExfSx7IngiOjUwOC44OTA2MjUsInkiOjExMX0seyJ4Ijo1MzMuODkwNjI1LCJ5IjoxMTF9XQ=="/><path id="L_Script_GeneratedGo_0" marker-end="url(#mermaid-nqxtecyhkb_flowchart-v2-pointEnd)" d="m693.557 84 12.514-6.167c12.514-6.166 37.542-18.5 55.205-24.666C778.94 47 789.24 47 794.389 47h5.15" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Script_GeneratedGo_0" data-points="W3sieCI6NjkzLjU1NjY0MDYyNSwieSI6ODR9LHsieCI6NzY4LjY0MDYyNSwieSI6NDd9LHsieCI6ODAzLjUzOTA2MjUsInkiOjQ3fV0="/><path id="L_Script_GeneratedGRPC_0" marker-end="url(#mermaid-nqxtecyhkb_flowchart-v2-pointEnd)" d="m693.557 138 12.514 6.167c12.514 6.166 37.542 18.5 53.556 24.666S782.641 175 786.141 175h3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Script_GeneratedGRPC_0" data-points="W3sieCI6NjkzLjU1NjY0MDYyNSwieSI6MTM4fSx7IngiOjc2OC42NDA2MjUsInkiOjE3NX0seyJ4Ijo3OTMuNjQwNjI1LCJ5IjoxNzV9XQ=="/></g><g class="nodes"><g id="flowchart-ProtoFiles-0" class="node default"><path d="M8 72h165.891v78H8.001z" class="basic label-container"/><rect class="label" transform="translate(38 87)"/></g><g id="flowchart-Docker-1" class="node default"><path d="M223.89 60h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(253.89 75)"/></g><g id="flowchart-Script-2" class="node default"><path d="M533.89 84h209.75v54H533.89z" class="basic label-container"/><rect class="label" transform="translate(563.89 99)"/></g><g id="flowchart-GeneratedGo-3" class="node default"><path d="M803.539 8h201.609v78h-201.61z" class="basic label-container"/><rect class="label" transform="translate(833.54 23)"/></g><g id="flowchart-GeneratedGRPC-4" class="node default"><path d="M793.64 136h221.407v78H793.64z" class="basic label-container"/><rect class="label" transform="translate(823.64 151)"/></g></g></g></svg>
</div>

The generation process [Makefile186-189](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L186-L189):

1. Runs Docker container with proto-builder image (version 0.14.0)
2. Mounts current directory as `/workspace`
3. Executes `scripts/protocgen.sh` inside container

Container details [Makefile181-182](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L181-L182):

- Image: `ghcr.io/cosmos/proto-builder:0.14.0`
- Uses user UID mapping for file permissions

### Additional Protobuf Commands

**Format protobuf files:**

```
make proto-format
```

Uses `clang-format` via Docker [Makefile191-194](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L191-L194)

**Lint protobuf files:**

```
make proto-lint
```

Uses `buf lint` via Docker [Makefile201-202](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L201-L202)

**Check breaking changes:**

```
make proto-check-breaking
```

Compares against main branch [Makefile204-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L204-L205)

**Sources:** [Makefile180-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L180-L205)

## Build System Architecture

### Make Target Dependencies

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-hngg779m36q" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-hngg779m36q .edge-thickness-normal{stroke-width:1px}#mermaid-hngg779m36q .edge-pattern-solid{stroke-dasharray:0}#mermaid-hngg779m36q .marker{fill:#999;stroke:#999}#mermaid-hngg779m36q .marker.cross{stroke:#999}#mermaid-hngg779m36q .label,#mermaid-hngg779m36q svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-hngg779m36q svg{font-size:16px}#mermaid-hngg779m36q .label{color:#333}#mermaid-hngg779m36q .node circle,#mermaid-hngg779m36q .node path,#mermaid-hngg779m36q .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-hngg779m36q .node .label{text-align:center}#mermaid-hngg779m36q .flowchart-link{stroke:#999;fill:none}#mermaid-hngg779m36q :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-hngg779m36q_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hngg779m36q_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hngg779m36q_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hngg779m36q_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hngg779m36q_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-hngg779m36q_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_Build_BuildFlags_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="m186.644 166-6.795 6.167c-6.795 6.166-20.384 18.5-20.173 30.41s14.223 23.399 21.229 29.143l7.007 5.744" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Build_BuildFlags_0" data-points="W3sieCI6MTg2LjY0NDEwNDAwMzkwNjI1LCJ5IjoxNjZ9LHsieCI6MTQ1Ljg3NSwieSI6MjAzfSx7IngiOjE5MS4wMDQ4ODI4MTI1LCJ5IjoyNDB9XQ=="/><path id="L_Build_Builddir_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="m285.676 147.921 71.288 9.18c71.287 9.18 213.863 27.539 340.067 44.824s236.038 33.492 290.955 41.597l54.916 8.104" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Build_Builddir_0" data-points="W3sieCI6Mjg1LjY3NTc4MTI1LCJ5IjoxNDcuOTIxMzg4OTM2OTE5Mzl9LHsieCI6NzEzLjQwMjM0Mzc1LCJ5IjoyMDN9LHsieCI6MTA0Ni44NTkzNzUsInkiOjI1Mi4yMTAxNDk0MzExODg2OH1d"/><path id="L_BuildLinux_Build_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="M97.648 62v4.167c0 4.166 0 12.5 8.905 20.566s26.712 15.864 35.617 19.763l8.904 3.899" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BuildLinux_Build_0" data-points="W3sieCI6OTcuNjQ4NDM3NSwieSI6NjJ9LHsieCI6OTcuNjQ4NDM3NSwieSI6ODd9LHsieCI6MTU0LjczNzkwNTY0OTAzODQ1LCJ5IjoxMTJ9XQ=="/><path id="L_Install_GoSum_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="m513.922 144.093 140.026 9.818c140.026 9.817 420.078 29.453 560.104 44.771S1354.078 225 1354.078 230.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Install_GoSum_0" data-points="W3sieCI6NTEzLjkyMTg3NSwieSI6MTQ0LjA5MjYzMzMyNjc3MTQ4fSx7IngiOjEzNTQuMDc4MTI1LCJ5IjoyMDN9LHsieCI6MTM1NC4wNzgxMjUsInkiOjI0MH1d"/><path id="L_Install_BuildFlags_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="m397.625 166-9.973 6.167c-9.972 6.166-29.918 18.5-50.279 30.506s-41.14 23.687-51.529 29.527l-10.389 5.84" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Install_BuildFlags_0" data-points="W3sieCI6Mzk3LjYyNSwieSI6MTY2fSx7IngiOjMzNy43ODkwNjI1LCJ5IjoyMDN9LHsieCI6MjcxLjk2ODYyNzkyOTY4NzUsInkiOjI0MH1d"/><path id="L_ProtoAll_ProtoFormat_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="m838.748 62 8.293 4.167c8.294 4.166 24.88 12.5 33.174 20.166C888.508 94 888.508 101 888.508 104.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ProtoAll_ProtoFormat_0" data-points="W3sieCI6ODM4Ljc0ODE5NzExNTM4NDYsInkiOjYyfSx7IngiOjg4OC41MDc4MTI1LCJ5Ijo4N30seyJ4Ijo4ODguNTA3ODEyNSwieSI6MTEyfV0="/><path id="L_ProtoAll_ProtoLint_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="m867.516 47.722 42.454 6.547c42.454 6.546 127.363 19.638 169.818 29.685C1122.242 94 1122.242 101 1122.242 104.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ProtoAll_ProtoLint_0" data-points="W3sieCI6ODY3LjUxNTYyNSwieSI6NDcuNzIyMzI3NzU3OTU3NjV9LHsieCI6MTEyMi4yNDIxODc1LCJ5Ijo4N30seyJ4IjoxMTIyLjI0MjE4NzUsInkiOjExMn1d"/><path id="L_ProtoAll_ProtoGen_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="m715.987 62-10.652 4.167c-10.651 4.166-31.954 12.5-42.605 20.166C652.078 94 652.078 101 652.078 104.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ProtoAll_ProtoGen_0" data-points="W3sieCI6NzE1Ljk4NjYyODYwNTc2OTMsInkiOjYyfSx7IngiOjY1Mi4wNzgxMjUsInkiOjg3fSx7IngiOjY1Mi4wNzgxMjUsInkiOjExMn1d"/><path id="L_BuildDocker_Build_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="M335.141 62v4.167c0 4.166 0 12.5-8.905 20.566s-26.712 15.864-35.617 19.763l-8.904 3.899" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BuildDocker_Build_0" data-points="W3sieCI6MzM1LjE0MDYyNSwieSI6NjJ9LHsieCI6MzM1LjE0MDYyNSwieSI6ODd9LHsieCI6Mjc4LjA1MTE1Njg1MDk2MTU1LCJ5IjoxMTJ9XQ=="/><path id="L_Clean_Builddir_0" marker-end="url(#mermaid-hngg779m36q_flowchart-v2-pointEnd)" d="m1284.977 166-9.973 6.167c-9.973 6.166-29.918 18.5-46.897 30.41s-30.991 23.399-37.997 29.143l-7.006 5.744" class="edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Clean_Builddir_0" data-points="W3sieCI6MTI4NC45NzY1NjI1LCJ5IjoxNjZ9LHsieCI6MTIyNS4xNDA2MjUsInkiOjIwM30seyJ4IjoxMTgwLjAxMDc0MjE4NzUsInkiOjI0MH1d" style="stroke-dasharray:2"/></g><g class="nodes"><g id="flowchart-Build-0" class="node default"><path d="M147.114 112h138.563v54H147.114z" class="basic label-container"/><rect class="label" transform="translate(177.113 127)"/></g><g id="flowchart-Install-1" class="node default"><path d="M368.656 112h145.266v54H368.656z" class="basic label-container"/><rect class="label" transform="translate(398.656 127)"/></g><g id="flowchart-ProtoAll-2" class="node default"><path d="M702.5 8h165.016v54H702.5z" class="basic label-container"/><rect class="label" transform="translate(732.5 23)"/></g><g id="flowchart-ProtoGen-3" class="node default"><path d="M563.922 112h176.313v54H563.922z" class="basic label-container"/><rect class="label" transform="translate(593.922 127)"/></g><g id="flowchart-ProtoFormat-4" class="node default"><path d="M790.235 112h196.547v54H790.235z" class="basic label-container"/><rect class="label" transform="translate(820.234 127)"/></g><g id="flowchart-ProtoLint-5" class="node default"><path d="M1036.781 112h170.922v54h-170.922z" class="basic label-container"/><rect class="label" transform="translate(1066.781 127)"/></g><g id="flowchart-Clean-6" class="node default"><path d="M1257.703 112h141.875v54h-141.875z" class="basic label-container"/><rect class="label" transform="translate(1287.703 127)"/></g><g id="flowchart-BuildDocker-7" class="node default"><path d="M237.297 8h195.688v54H237.297z" class="basic label-container"/><rect class="label" transform="translate(267.297 23)"/></g><g id="flowchart-BuildLinux-8" class="node default"><path d="M8 8h179.297v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 23)"/></g><g id="flowchart-GoSum-9" class="node default"><path d="M1297.297 240h113.563v54h-113.563z" class="basic label-container"/><rect class="label" transform="translate(1327.297 255)"/></g><g id="flowchart-BuildFlags-10" class="node default"><path d="M111.993 240h223.89v54h-223.89z" class="basic label-container"/><rect class="label" transform="translate(141.992 255)"/></g><g id="flowchart-Builddir-11" class="node default"><path d="M1046.86 240h200.437v54H1046.86z" class="basic label-container"/><rect class="label" transform="translate(1076.86 255)"/></g></g></g></svg>
</div>

### Build Variables

| Variable | Default | Description |
| --- | --- | --- |
| `VERSION` | Git describe output | Semantic version from git tags |
| `COMMIT` | Git commit hash | Current commit SHA |
| `BUILDDIR` | `./build` | Output directory for binaries |
| `LEDGER_ENABLED` | `true` | Enable hardware wallet support |
| `LINK_STATICALLY` | `false` | Create statically-linked binary |

**Sources:** [Makefile1-15](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L1-L15) [Makefile66-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L66-L84)

## Cleaning Build Artifacts

Remove compiled binaries:

```
make clean
```

This removes all contents of the `build/` directory [Makefile83-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L83-L84):

```
clean:
	rm -rf $(BUILDDIR)/*
```

**Note:** This does not clean:

- Generated protobuf files (those are committed)
- Installed binaries in `$GOPATH/bin`
- Docker images or containers

**Sources:** [Makefile83-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L83-L84)

## Common Build Scenarios

### Development Build

Standard build with ledger support:

```
make build
```

### CI/CD Build

Static binary without ledger:

```
LEDGER_ENABLED=false LINK_STATICALLY=true make build-linux
```

### Quick Iteration

Install directly to PATH after code changes:

```
make install
```

### After Proto Changes

Regenerate protobuf files and rebuild:

```
make proto-gen
make build
```

### Clean Rebuild

Remove artifacts and rebuild from scratch:

```
make clean
make build
```

**Sources:** [Makefile66-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L66-L84) [Makefile180-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L180-L205)
