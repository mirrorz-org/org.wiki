Welcome to MirrorZ wiki! In this wiki, the design of MirrorZ is explained.

## For end user

MirrorZ consists of the following services:

* <https://mirrorz.org/>: frontend with dynamic, real-time content
* <https://mirrorz.org/_/>: frontend with static, not-so-real-time content
* oh-my-mirrorz: Speedtest script
* mirrorz-302: backend for redirecting user requests to their "optimal" mirror site
* mirrorz-search: backend for searching (experimental)
* mirrorz-monitor: used by the above two services, also for users to check the status of mirror sites

## For mirror site

Note: Unless one mirror site gives their consent, MirrorZ would not include them in any of its services.

As there are multiple services, one mirror site can choose which services to participate in by selectively providing the following data and editing the config.

### mirrorz.json

The format is defined at <https://github.com/tuna/mirrorz#data-format-v15-draft>. For each mirror site, they should provide this data for the frontends, oh-my-mirrorz and monitor to work.

One mirror site has two ways of providing mirrorz.json

#### Provide mirrorz.json on their server

Namely the mirror site exposes one single url for MirrorZ to use.

* To enable dynamic frontend, add the url in [mirrorz-config/config/mirrorz.org.json:upstream_mirrors](https://github.com/mirrorz-org/mirrorz-config) and [enable CORS for mirrorz.org](https://github.com/tuna/mirrorz/pull/60#issuecomment-884801035)
* To enable static frontend and oh-my-mirrorz.py, add the url in [mirrorz-config/config/mirrorz.org.json:mirrors](https://github.com/mirrorz-org/mirrorz-config)
* To enable monitor, add the url in [mirrorz-config/config/mirrorz.org.json:monitor_mirrors](https://github.com/mirrorz-org/mirrorz-config)

#### Provide a `parser` to MirrorZ

A [parser](https://github.com/mirrorz-org/mirrorz-parser) transforms their data (e.g. tunasync.json) to mirrorz.json.

Once mirrorz.json is provided in `mirrorz-parser`,
* To enable dynamic frontend, add the parser in [mirrorz-config/config/mirrorz.org.json:upstream_parser](https://github.com/mirrorz-org/mirrorz-config) and [enable CORS for mirrorz.org](https://github.com/tuna/mirrorz/pull/60#issuecomment-884801035) on the data the mirror site provides
* To enable static frontend and oh-my-mirrorz.py, add the parser in [mirrorz-config/config/mirrorz.org.json:mirrors_legacy](https://github.com/mirrorz-org/mirrorz-config). MirrorZ would periodically generate a mirrorz.json.
* To enable monitor, add the parser in [mirrorz-config/config/mirrorz.org.json:monitor_parser](https://github.com/mirrorz-org/mirrorz-config)

### mirrorz.d.json

This is an extension to mirrorz.json. Currently it needs much review and revision from mirror sites, devs and users.

This is part of the milestone of mirrors.edu.cn

By providing this file, mirror site is aware of potential traffic being redirected to them.