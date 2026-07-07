## Release

1. Update CHANGELOG.adoc and add new release notes
1. Run `tree-sitter version <version> && npm run generate` to update the version in all relevant places
1. Submit PR and merge. Commit message:
   ```
   git commit -m "Prepare <version> release"
   ```   
1. After merge:
   ```
   git checkout main
   git pull upstream main
   git tag -a v<VERSION> -m "Release version <VERSION>"
   ```
1. Push to upstream
   ```
   git push upstream refs/tags/v<VERSION>
   ```
