# seattlesinner.com: duplicate of theguitardougreport.com

seattlesinner.com serves the same site as theguitardougreport.com. The site lives in
[douggarceau/seattlesinner](https://github.com/douggarceau/seattlesinner); this repo is only a copy.

Every 15 minutes (and on demand from the Actions tab), `.github/workflows/mirror.yml` copies
that repo here unchanged and commits it, and GitHub Pages republishes. Only `CNAME`
(`seattlesinner.com`) and this repo's own notes and workflow differ.

Never edit site files here: the next copy overwrites them. Make every change in douggarceau/seattlesinner.
