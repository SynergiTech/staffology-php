# Generate The Library From YAML

To generate an updated library you will first need to replace swagger.json with the latest version from https://github.com/SynergiTech/staffology-swagger.

Once this is done you can run the following from the root of this project to generate the library. You will need to have docker installed to do this.

```sh
docker run --rm -v "$(pwd):/local" openapitools/openapi-generator-cli generate \
    --input-spec /local/generate/swagger.json \
    --config /local/generate/config.yaml \
    --generator-name php-nextgen \
    --git-user-id synergitech \
    --git-repo-id staffology-php \
    --global-property apiTests=false,modelTests=false \
    --output /local
```
