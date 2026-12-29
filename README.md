<img src="./assets/jaipur.webp" width="100%" alt="Jatin Chandolia — a rooftop coding desk overlooking Jaipur’s Hawa Mahal at sunset">

<p align="center">
  <a href="https://www.linkedin.com/in/jatin-chandolia-130b32372/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:chandoliajatin08@gmail.com">Email me</a> &nbsp;·&nbsp;
  <a href="https://github.com/search?q=is%3Apr+author%3Achandoliajatin08+is%3Apublic&amp;type=pullrequests">Pull requests</a> &nbsp;·&nbsp;
  <a href="https://github.com/chandoliajatin08/chandoliajatin08/blob/main/profile-3d-city.svg">3D calendar</a>
</p>

I’m an AI student at **NIAT Jaipur**. I contribute to Python projects, work with sensors and LoRa radios, and build 3D games for the web.

## Open source

**[Django · Admin translations](https://github.com/django/django/pull/22579)**<br>
Why did `First name` stay in English when the rest of the admin log was in French? The translation key was `first name`. My patch translates the label before capitalizing it, so the log shows `Prénom`.

**[Tigrbl · Cache eviction](https://github.com/tigrbl/tigrbl/pull/210) · Merged**<br>
A full cache could evict a live entry while keeping an expired one. The fix clears expired entries first. A test clock lets us reproduce the bug without waiting for entries to expire.

**[DBpedia · Python client](https://github.com/dbpedia/databus-python-client/pull/189)**<br>
In Python, `bool` is a subclass of `int`. That let `max_attempts: true` slip through a workflow’s integer check. My PR catches it before the first step runs.

## Projects

| Project | What I built |
| --- | --- |
| [**ANVESHAK**](https://github.com/chandoliajatin08/ANVESHAK) | I led the team behind this smart helmet for underground mines. I worked on sensors, the LoRa gateway, and [preventing duplicate alerts](https://github.com/Nishchhal007/ANVESHAK/pull/16). [Try the demo](https://anveshak-lab.kazuya-kun-0873.chatgpt.site) with simulated readings. |
| [**Apex&nbsp;Drift&nbsp;GT**](https://github.com/chandoliajatin08/ApexDrift) | A 3D browser racing game built with React and Three.js. The [driving code](https://github.com/chandoliajatin08/ApexDrift/blob/main/src/game/state.js) handles steering, grip, and lap timing. |
| [**StayWise**](https://github.com/chandoliajatin08/staywise-jaipur-finder) | A TypeScript app for finding rooms and flats in Jaipur. [Explore the listings](https://staywise-jaipur-finder.vercel.app/) by neighbourhood, budget, and property type. |
