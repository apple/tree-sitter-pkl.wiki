## Release

1. Update CHANGELOG.adoc and add new release notes
1. Change version in `package.json`
1. Run `npm install --package-lock-only` to persist the changes to `package-lock.json`
1. Change version in `Cargo.toml`
1. Run `cargo update -p tree-sitter-pkl` to persist the changes to `Cargo.lock`
1. Submit PR and merge. Commit message:
   ```
   git commit -m "Prepare <version> release"
   ```   
1. After merge:
   ```
   git checkout main
   git pull upstream main
   git tag -a <VERSION> -m "Release version <VERSION>"
   ```
1. Push to upstream
   ```
   git push upstream refs/tags/<VERSION>
   ```
