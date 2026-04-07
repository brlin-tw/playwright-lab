# playwright-lab

Lab project for learning how to use Playwright for end-to-end testing.

<https://gitlab.com/brlin/playwright-lab>  
[![The GitLab CI pipeline status badge of the project's `main` branch](https://gitlab.com/brlin/playwright-lab/badges/main/pipeline.svg?ignore_skipped=true "Click here to check out the comprehensive status of the GitLab CI pipelines")](https://gitlab.com/brlin/playwright-lab/-/pipelines) [![GitHub Actions workflow status badge](https://github.com/brlin-tw/playwright-lab/actions/workflows/check-potential-problems.yml/badge.svg "GitHub Actions workflow status")](https://github.com/brlin-tw/playwright-lab/actions/workflows/check-potential-problems.yml) [![pre-commit enabled badge](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white "This project uses pre-commit to check potential problems")](https://pre-commit.com/) [![REUSE Specification compliance badge](https://api.reuse.software/badge/gitlab.com/brlin/playwright-lab "This project complies to the REUSE specification to decrease software licensing costs")](https://api.reuse.software/info/gitlab.com/brlin/playwright-lab)

\#playwright \#lab-projects

## Getting started

Run the following commands to set up the test environment and run the tests:

```bash
docker compose up -d
docker compose exec -it test-environment bash --login
cd /project
./dev-assets/deploy-test-environment.sh
```

Note that you need to run the following command instead to view the test report in the browser using <http://localhost:9323>:

```bash
npx playwright show-report --host 0.0.0.0
```

## Licensing

Unless otherwise noted([comment headers](https://reuse.software/spec-3.3/#comment-headers)/[REUSE.toml](https://reuse.software/spec-3.3/#reusetoml)), this product is licensed under [the 3.0 version of the GNU Affero General Public License](https://www.gnu.org/licenses/agpl-3.0.html), or any of its more recent versions of your preference.

This work complies to [the REUSE Specification](https://reuse.software/spec/), refer to the [REUSE - Make licensing easy for everyone](https://reuse.software/) website for info regarding the licensing of this product.
