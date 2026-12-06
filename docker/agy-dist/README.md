# agy release tarballs for building the agent image offline

docker/agent-gemini.Dockerfile downloads agy from storage.googleapis.com and checks its sha512. A machine that cannot reach that
host (in mainland China, say) builds from a local copy instead: put the tarball here under the name
`<build>-<file>`, for 1.5.19 `1.5.19-4821414830800896-cli_linux_x64.tar.gz` (x86_64) or
`1.5.19-4821414830800896-cli_linux_arm64.tar.gz` (arm64). The URLs and checksums are the Dockerfile's build args; the build
refuses a file whose sha512 differs. The tarballs are not committed (this directory's own .gitignore); the directory is, because
the Dockerfile copies it.
