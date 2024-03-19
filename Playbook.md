# TBD

## Manually deploy service
1. Get image tag and container name
    * If you want to deploy a canon or Omnisearch, see [here](#Get-image-tag-for-canons-and-omnisearch)
    * If not, see [here](#Get-image-tag-for-pipelines-that-use-the-default-piper-kubernetesDeploy-step)
2. Create a shell File in the root directory of the service you want to manually deploy. (suggested name: `manual_deploy.sh`)
3. Give access to this file with `chmod -x ./manual_deploy.sh`
4. Copy the content from [this script](#Script) into the file
5. Fill in the IMAGE_TAG variable with the image tag retrieved in step 1
6. Fill in the CONTAINER_NAME variable with the container name retrieved in step 1
7. Fill in the PROJECT_NAME with the name of the project.
8. Fill in the PROD_VALUES_FILE with the name of the file in which the production helm values are stored, e.g. `values_production`. If the project doesn't have a specific values file for prod, just leave this field empty as it'll default to `values.yaml`.
9. Connect to production cluster
10. Run the script `./manual_deploy.sh`.
---
### Get image tag for canons and omnisearch
1. Go to [Azure DevOps](https://dev.azure.com/hyperspace-pipelines/Concur-T2-PLMB/_build)
2. Click on the service you need to manually deploy.
3. Find the last full successful deployment (all checks are green).
4. Click on `1 artifact` right under the Build stage. <img width="255" alt="image" src="https://media.github.tools.sap/user/70259/files/a6f872b5-53fc-473d-be5b-dc67b555a17d">
5. Open the artifact and download the `build_info.json` file.
6. Open the downloaded file
7. Copy `IMAGE_TAG`. Should look something like: `0.0.1-20240314171727-c56fe69c5820f07d6e679bdaafdbbb81cdb2cbfb`
8. Copy `CONTAINER_NAME`. Should look something like: `concur-content/air-canon` <img width="619" alt="image" src="https://media.github.tools.sap/user/70259/files/5e30fdbc-6c12-487a-a8bf-90adc26c9de2">
---
### Get image tag for pipelines that use the default piper `kubernetesDeploy` step
1. Go to [Azure DevOps](https://dev.azure.com/hyperspace-pipelines/Concur-T2-PLMB/_build)
2. Click on the service you need to manually deploy.
3. Find the last full successful deployment (all checks are green).
4. Click on the Release stage
5. Click on the `kubernetesDeploy` step.
6. Find the line in which the helm upgrade command is printed out. See the like `running command` in the example: <img width="1178" alt="image" src="https://media.github.tools.sap/user/70259/files/2c171811-5f77-4206-8ec4-170abf9d92f0">
7. In that line, there will be a part which says `image.tag=XXXXX,` Extract the image tag from this
8. Also in that line, there will be a part which says `image.repository=deploy-releases-hyperspace-docker.common.repositories.cloud.sap/XXXXXX,` the XXXXX will be the container name.
     * Usually this is something like `concur-content/project-name`, but it can also just end up being the project name itself.

---
### Script
```bash
#!/bin/bash
set -euo pipefail

IMAGE_TAG=
# Example: 0.0.1-20240311090535-983f5f37be2bef6413404bcee68dd25a2a3e961b

CONTAINER_NAME=
# Example: concur-content/air-canon

PROJECT_NAME=
# Example: air-canon

PROD_VALUES_FILE=
# Do not use extensions!
# Example: values_production

if [ -z "$IMAGE_TAG" ]; then
  echo "Specify the Image Tag!"
  exit 1
fi

if [ -z "$CONTAINER_NAME" ]; then
  echo "Specify the Container Name!"
  exit 1
fi

if [ -z "$PROJECT_NAME" ]; then
  echo "Specify the Project Name!"
  exit 1
else
  HELM_CHART_PATH="./helm/$PROJECT_NAME"
fi

if [ -z "$PROD_VALUES_FILE" ]; then
  PROD_VALUES_FILE="./helm/$PROJECT_NAME/values.yaml"
  echo "Set values file to $PROD_VALUES_FILE"
else
  PROD_VALUES_FILE="./helm/$PROJECT_NAME/$PROD_VALUES_FILE.yaml"
  echo "Set values file to $PROD_VALUES_FILE"
fi

echo "Running helm upgrade command!"

helm upgrade --namespace default --install --wait --atomic --force --wait --debug \
  "$PROJECT_NAME" \
  "$HELM_CHART_PATH" \
  --values "$PROD_VALUES_FILE" \
  --set "image.repository=deploy-releases-hyperspace-docker.common.repositories.cloud.sap/$CONTAINER_NAME" \
  --set "image.tag=$IMAGE_TAG" \
  --set "image.$CONTAINER_NAME.repository=deploy-releases-hyperspace-docker.common.repositories.cloud.sap/$CONTAINER_NAME" \
  --set "image.$CONTAINER_NAME.tag=$IMAGE_TAG"
```

---
### Restart Service
1. Connect to production cluster
2. Run `kubectl rollout restart deployment <SERVICE-NAME> -n default`
   * Example: `kubectl rollout restart deployment air-canon -n default`
---


