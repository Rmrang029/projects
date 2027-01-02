# projects

Password-locked project dashboards served at `https://collinvaness.com/projects/<project number>/`.

- Every page here is encrypted (AES-256-GCM, key from a team passphrase via PBKDF2-SHA256). Nothing readable is published.
- The MCW Project AI (PAIL) rebuilds and republishes each dashboard from its project record. Each publish replaces the whole branch with one commit, so old copies aren't kept.
- Don't edit by hand. Don't add a CNAME: this repo is served under the collinvaness.com domain of `Rmrang029.github.io`.
