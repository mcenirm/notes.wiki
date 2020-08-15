
"go get github.com/myaccount/myrepo" clones using "https" git remote not "ssh", so "git push" requires setting up a personal access token first https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token

non-public modules? https://golang.org/cmd/go/#hdr-Module_configuration_for_non_public_modules GOPRIVATE=github.com/myaccount

