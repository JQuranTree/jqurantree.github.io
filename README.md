# jqurantree.github.io

Sources for <https://jqurantree.github.io>.

This repository holds no documentation of its own. The workflow in
[`.github/workflows/pages.yml`](.github/workflows/pages.yml) checks out
[JQuranTree/jqurantree](https://github.com/JQuranTree/jqurantree) and publishes
two things from it:

| Path | Built from | Tool |
| --- | --- | --- |
| `/` | `docs/` | [mdBook](https://rust-lang.github.io/mdBook/) |
| `/api/` | `src/main/java/` | Javadoc |

The build runs on every push here, once a day, and on demand via **Actions →
Deploy JQuranTree docs → Run workflow**. A push to the library repository
cannot trigger a run here, so use the manual trigger to publish documentation
changes straight away.
