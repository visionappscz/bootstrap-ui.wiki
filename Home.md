Welcome to the bootstrap-ui wiki!

## Releasing New Version

1. Update version number in `package.json`
2. `$ grunt dist`
3. `$ git commit -m "Bump version"`
4. `$ git tag <SEMANTIC_VERSION_NUMBER>`
5. `$ git push --follow-tags`
6. Add the version with change log to [GitHub Releases page](https://github.com/visionappscz/bootstrap-ui/releases)
7. Deploy docs to production
