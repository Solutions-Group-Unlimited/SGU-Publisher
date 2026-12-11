# SGU-Publisher

Keyless publisher for Solutions Group Unlimited's public NuGet packages.

Our Azure DevOps pipeline (`Nuget_Build.yml`) attaches the finished `.nupkg` to a release of this
repository. Publishing the release runs `.github/workflows/publish-nuget.yml`, which uses
nuget.org Trusted Publishing (OIDC) to get a one-hour API key and push the package.
No long-lived nuget.org API key is stored anywhere. This repository holds no source code of the packages.
