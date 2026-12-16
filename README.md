# NOAA/NWS/Office of Modeling and Development (OMD) GitHub CI Action Workflow

This repository contains the GitHub CI action workflow for OMD. 

Serves as a centralized hub of reusable CI workflow templates designed to standardize pull request checks during development and implementation across all organization projects.

## Team

Code Manager: Lin Gan

* `README.md` - https://github.com/NOAA-EMC/omd-ci-workflow/blob/main/README.md
* `LICENSE` - https://github.com/NOAA-EMC/omd-ci-workflow/blob/main/LICENSE
* `DISCLAIMER` - https://github.com/NOAA-EMC/omd-ci-workflow/blob/main/DISCLAIMER 

## To use the shared CI
* Create CI hpc_standard_bash.yml with the following contain in your .github/workflows location and run action CI.
{% raw %}
```yaml
---
name: hpc_standard_bash

"on":
  push:
  pull_request:
  workflow_dispatch:

permissions:
  actions: read
  contents: read

jobs:
  hpc-bash:
    uses: NOAA-EMC/omd-ci-workflow/.github/workflows/hpc_standard_bash.yml@cc86c0f6bf02bf6b6ef957d51ab566398743ba9d
    permissions:
      actions: read
      contents: read
    with:
      exclude_file: ".github/workflows/exclude_file_hpc_standard_bash.lst"
      source_path: "SCRIPTDIR:ush:ush/bash_utils:dev/ush"
      artifact_name: "ci_artifact_bash"
      workspace_artifact_dir: ""
      timeout_minutes: 30
```
{% endraw %}
      contents: read
    with:
      exclude_file: ".github/workflows/exclude_file_hpc_standard_bash.lst"
      source_path: "SCRIPTDIR:ush:ush/bash_utils:dev/ush"
      artifact_name: "ci_artifact_bash"
      workspace_artifact_dir: ""
      timeout_minutes: 30
