Steps to release a new version:
* Push changes
* Bump version number in [package.json](../blob/nnue/src/emscripten/public/package.json#L3)
* Tag commit
* Wait for [release workflow](../blob/nnue/.github/workflows/ci.yml#L112-L119) to automatically push release to NPM 
