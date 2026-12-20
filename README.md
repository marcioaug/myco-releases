# myco releases

This repository holds the releases of `myco`, the command-line tool of
Mycelium, and nothing else. The source code of `myco` lives in another
repository, which is private. Each release names the commit it was built
from.

## What a release holds

Each release on the
[releases page](https://github.com/marcioaug/myco-releases/releases) has:

| File | What it is |
|------|------------|
| `myco-<version>-linux-amd64` | `myco` for Linux on x86-64 |
| `myco-<version>-linux-arm64` | `myco` for Linux on ARM64 |
| `myco-release.signed` | The release's description, signed |

`myco-release.signed` states the version, the commit, the date, and the
size and SHA-256 of every binary. It is a
[signed note](https://pkg.go.dev/golang.org/x/mod/sumdb/note) of Go
(Ed25519), and carries one signature or more.

## How `myco` uses it

`myco self-update` reads `myco-release.signed` from this repository's
latest release (or from `--version`'s), and installs nothing unless a key
that it was built with signed it and every binary has the SHA-256 that the
file states. A pre-release is never the latest: install one with
`myco self-update --version`.

## Check a binary by hand

The first `myco` you install cannot check itself. Check it, or any binary
here, against the public keys below.

1. Download the binary and `myco-release.signed` of one release into an
   empty directory.
2. Check the signature. In another empty directory, with Go 1.26 or later,
   save this as `main.go`:

   ```go
   // Prints the text of a signed note when a key given as an argument
   // signed it, and fails otherwise.
   package main

   import (
       "fmt"
       "io"
       "os"

       "golang.org/x/mod/sumdb/note"
   )

   func main() {
       var verifiers []note.Verifier
       for _, key := range os.Args[1:] {
           verifier, err := note.NewVerifier(key)
           if err != nil {
               fail(err)
           }
           verifiers = append(verifiers, verifier)
       }
       signed, err := io.ReadAll(os.Stdin)
       if err != nil {
           fail(err)
       }
       opened, err := note.Open(signed, note.VerifierList(verifiers...))
       if err != nil {
           fail(err)
       }
       for _, signature := range opened.Sigs {
           fmt.Fprintln(os.Stderr, "signed by", signature.Name)
       }
       fmt.Print(opened.Text)
   }

   func fail(err error) {
       fmt.Fprintln(os.Stderr, err)
       os.Exit(1)
   }
   ```

   Then run it with the public keys below:

   ```bash
   go mod init check && go get golang.org/x/mod@v0.43.0
   go run . myco-release-1+5a628754+AVUvcBXpYjx4V7BP9j/0C307RAlARZVEnTiVVlh/Rlqh \
     myco-release-recovery-1+a1e44ff4+AQrKKhN19KTqm3BC2wwtcL+Hg0pfyW2KjH2ZT4zn7sb6 <path/to/myco-release.signed >description.json
   ```

   It says who signed, and writes the description, only when one of those
   keys signed the file. Any other answer means: do not install it.
3. Check that the description is of the version you want
   (`jq -r .version description.json`), then check the binary, in the
   directory where you downloaded it:

   ```bash
   jq -r '.files[] | "\(.sha256)  \(.name)"' path/to/description.json |
     sha256sum --check --ignore-missing
   ```

   It must say `OK` for the binary.
4. Install the binary as `myco`, and keep `myco-release.signed` beside it,
   in the same directory. `myco upgrade` sends machines only the builds of
   a signed release, and `myco self-update` reads that file. Then run
   `myco self-update --version VERSION` with the release's version: it
   puts the release's builds for machines (`myco-linux-amd64`,
   `myco-linux-arm64`) beside `myco`.

## Public keys

A release must be signed by one of these keys. The first signs every
release; the second, the recovery key, signs only when the first is gone.

```text
myco-release-1+5a628754+AVUvcBXpYjx4V7BP9j/0C307RAlARZVEnTiVVlh/Rlqh
myco-release-recovery-1+a1e44ff4+AQrKKhN19KTqm3BC2wwtcL+Hg0pfyW2KjH2ZT4zn7sb6
```

When the keys change, a release says so in its notes, and names the
release to install first.
