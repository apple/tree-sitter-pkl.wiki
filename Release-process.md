## Release
1. Change version in `package.json`
2. Run `npm install --package-lock-only` to persist the changes to `package-lock.json`
3. Change version in `Cargo.toml`
4. Run `cargo update -p tree-sitter-pkl` to persist the changes to `Cargo.lock`
5. Commit and create a tag. Make sure the tag has a "v" prefix.
   ```
   git commit -m "Prepare <version> release"
   git tag -a v<VERSION> -m "Release version <VERSION>"
   ```
6. Push to upstream
   ```
   git push --follow-tags
   ```
