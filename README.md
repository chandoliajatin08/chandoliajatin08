<img src="./assets/jaipur.webp" width="100%" alt="Jatin Chandolia — a rooftop coding desk overlooking Jaipur’s Hawa Mahal at sunset">

<p align="center">
  <a href="https://www.linkedin.com/in/jatin-chandolia-130b32372/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:chandoliajatin08@gmail.com">Email me</a> &nbsp;·&nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3Achandoliajatin08+is%3Apublic&amp;type=pullrequests">Pull requests</a> &nbsp;·&nbsp;
  <a href="https://github.com/chandoliajatin08/chandoliajatin08/blob/main/profile-3d-city.svg">3D calendar</a>
</p>

I’m **Jatin**, an AI student at **NIAT Jaipur**. I’m learning Python by fixing bugs in open source. My current interests are Django’s translation system and how to paginate large database queries.

## Python contributions

**[Django · Translating admin history](https://github.com/django/django/pull/22579)**<br>
A French log showed `First name` because the catalogue key was `first name`. Translating before capitalizing restores `Prénom`. The follow-up keeps custom labels intact and handles fields that exist only on the form. [Review and follow-up](https://github.com/django/django/pull/22579#issuecomment-8188811512) · [Regression tests](https://github.com/django/django/blob/9a8144079547333d2393506c621b587992dd15e3/tests/admin_utils/test_logentry.py)

**[Tigrbl · Cache eviction](https://github.com/tigrbl/tigrbl/pull/210) · Merged**<br>
A full cache evicted an older, live entry while an expired entry stayed in memory. The fix reclaims expired entries first. The [tests use a controlled clock](https://github.com/tigrbl/tigrbl/blob/cbcce84698ed0298ebe27c7a9cbfc8184c80ccfa/pkgs/090_engines/tigrbl_engine_inmemcache/tests/test_expired_eviction.py) so they can reproduce the failure without pausing.

**[DBpedia · Workflow retries](https://github.com/dbpedia/databus-python-client/pull/189)**<br>
Python treats `bool` as a subclass of `int`, so `max_attempts: true` passed an integer check. The proposed fix rejects boolean retry counts and non-finite delays before the workflow runs. [Parser and tests](https://github.com/dbpedia/databus-python-client/pull/189/files)

<sub>OpenAI Codex helped investigate these issues, wrote the patches and tests, and ran the checks. Each PR describes its role.</sub>

## Projects

| Project | What to explore |
| --- | --- |
| **[ANVESHAK](https://github.com/chandoliajatin08/ANVESHAK)** · Hardware & telemetry | I led the student team and worked on the helmet sensors and LoRa gateway. See [how we handle repeated readings](https://github.com/Nishchhal007/ANVESHAK/pull/16) or [try the simulated dashboard](https://anveshak-lab.kazuya-kun-0873.chatgpt.site). |
| **[StayWise](https://github.com/chandoliajatin08/staywise-jaipur-finder)** · TypeScript & Supabase | [Find a flat in Jaipur](https://staywise-jaipur-finder.vercel.app/search?kind=flat&maxBudget=15000) and follow the search from [URL filters to a database query](https://github.com/chandoliajatin08/staywise-jaipur-finder#how-search-works). |
| **[Apex Drift GT](https://github.com/chandoliajatin08/ApexDrift)** · React & Three.js | [Drive](https://apex-drift-00.vercel.app/) on two circuits or inspect the [physics checks for each car](https://github.com/chandoliajatin08/ApexDrift/blob/dd9acc482de68f02dab947262f37fb81febc88e8/scripts/physics-check.mjs). |
| **[Ganesha Dash](https://github.com/chandoliajatin08/ganesha-dash)** · Browser game | A six-chapter runner built in a single HTML file. Time a transformation to turn a barrier into a path. |
