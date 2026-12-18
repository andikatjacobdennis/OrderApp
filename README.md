# OrderApp

OrderApp takes orders from customers and works out the total. It is the sample app of the
[Azure DevOps Tutorial](https://github.com/andikatjacobdennis/Azure-DevOps-Tutorial-Interview-Questions)
on the [@Ajdcode](https://www.youtube.com/@Ajdcode) YouTube channel (video 9: GitHub Actions and Azure DevOps together).

- `/total?amount=100` returns the total of an order: `90`.
- `/version` shows which build is running.
- The discount rules are in `src/OrderApp.Discounts`.

## Build and test

```powershell
dotnet test OrderApp.slnx
dotnet run --project src/OrderApp
```

## Pipelines

- `.github/workflows/ci.yml`: GitHub Actions builds and tests every push and pull request, and deploys `main` to the
  dev web app in Azure with OpenID Connect (no secret).
- `.github/workflows/build.yml`: the reusable build and test workflow.
- `azure-pipelines.yml`: Azure Pipelines builds the same code from GitHub.

The Azure resources are described in `infra/` (Bicep). The web app in the workflow is the tutorial's own; use your
own names when you follow the lab.
