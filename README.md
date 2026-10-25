# splent_spl_openhubs

`openhubs_spl`, the OpenHubs product line of [SPLENT](https://splent.io): open
research data hubs. A generic repository core (datasets, files, publication,
discovery) with pluggable artifact types, of which UVL feature models are the
first, and the identity, site and platform features every hub picks from.
uvlhub is one product of it, `uvlhub_splent`; `filehub_splent`, a hub of
files of any kind, is the second.

| | |
|---|---|
| Model | `openhubs_spl.uvl`, in this repository |
| Published | Version 9 on [UVLHub](https://www.uvlhub.io), DOI [10.5281/zenodo.23639256](https://doi.org/10.5281/zenodo.23639256) (`metadata.toml`) |
| Working copy | Ahead of version 9 by three changes: `dataset_api`, the REST API out of dataset (change 13); `generic_files`, a hub of files of any kind (14); and explore without Elasticsearch (15) |
| Needs | splent_cli 1.40.0 or later, which reads [parameter nodes](#parameter-nodes); splent_cli 1.45.0 and splent_framework 1.27.0 or later for `generic_files`, the node of a list without choices |
| Products | `uvlhub_splent` (uvlhub 3.0) and `filehub_splent` |

```bash
splent spl:fetch openhubs_spl
splent product:create my_hub --spl openhubs_spl
```

A product resolves the model from the working copy at the workspace root
(`splent_spl_openhubs/`), then from `.splent_cache/spls/`, then from UVLHub by
the DOI its `[tool.splent.spl_model]` names, so a product in this workspace
validates against the working copy, and a clone elsewhere against the
published version.

## The tree

```
openhubs_spl
├── plataforma                 mandatory
│   ├── theme, settings, public            mandatory
│   ├── session                            mandatory, alternative: session_filesystem | session_redis
│   └── admin, mail, redis, nginx, elasticsearch, autodeploy, backup,
│       observability, audit, analytics, mailhog, phpmyadmin      optional
├── identidad                  mandatory
│   ├── auth                               mandatory
│   └── profile (academic_profile), signup, reset, confirmemail,
│       identities (or: orcid | github),
│       captcha (alternative: recaptcha | cloudflare | captcha_image),
│       apikeys                            optional
├── repositorio                mandatory
│   ├── dataset, hubfile                   mandatory
│   ├── publicacion                        mandatory, or: zenodo | local_publication
│   ├── tipo_artefacto                     mandatory, or: uvl (factlabel, generator) | generic_files
│   └── curation, legacy_urls, dataset_api, apidocs, rating, explore,
│       search, statistics, citation       optional
└── sitio                      optional
    └── team, media, legal, about          optional
```

- **The core holds any file.** dataset and hubfile name no artifact type.
  The type is a feature of `tipo_artefacto` that registers itself in
  hubfile's registry of file types: `uvl` is the UVL layer, and
  `generic_files` stands for hubfile's own generic type, which takes the
  extensions `HUBFILE_FILE_EXTENSIONS` names. A hub may take both; a hub that
  takes no file at all is not a configuration, since the group refuses it.
  Version 9 still has `uvl` as the only child, so there a hub without UVL is
  not one of the line's configurations. explore and statistics name no
  artifact type either: uvl, factlabel and rating fill their registries of
  facets, orders and dashboard slots when the product has them, so neither
  requires them.
- **Publication is an interface.** `publicacion` is an or-group of dataset's
  publication providers (its `DepositionProvider`): `zenodo` deposits on
  Zenodo with a DOI, `local_publication` publishes on the hub under an
  identifier of its own. A product installs one or both, and each dataset is
  published through one of them.
- **The REST API is optional.** `dataset_api` serves `/api/v1/datasets*` and
  takes apikeys' tokens, and dataset no longer requires apikeys, so a hub
  without an API leaves both out.
- **Search needs no index.** explore answers from the database when the
  product has no elasticsearch (explore 0.7.0), so a light hub runs no search
  node. `search`, the catalog's product-wide search, still requires it.
- **The concrete parents** (`profile`, `identities`, `captcha`) are features
  with code of their own, which their children import.

## Parameter nodes

A node with a `param` attribute and no package stands for a value of a
feature's parameter, one the feature marks `uvl = true` in its
`[tool.splent.config_schema]`. `product:validate` selects it from the
product's `[tool.splent.config]` before solving, so a constraint can hold a
value to the feature it needs. A node with a `value` is selected when the
parameter has that value (or holds it, for a list); a node with no `value`,
of a list without choices, when the list is not empty. The nodes are matched
by these two attributes, never by their names.

| Parameter | Nodes | What they ask |
|---|---|---|
| `OBSERVABILITY_BACKEND` | `errors_glitchtip`, `errors_sentry`, `errors_email`, `errors_none` (alternative, mandatory under observability) | `errors_email => mail` |
| `OBSERVABILITY_ALERT_CHANNELS` | `alerts_email`, `alerts_matrix`, `alerts_telegram` (or, optional) | `alerts_email => mail` |
| `CAPTCHA_PROTECTED_FORMS` | `captcha_on_signup`, `captcha_on_login`, `captcha_on_reset` (or) | `captcha_on_signup => signup`, `captcha_on_reset => reset`. contact, comment and careers have no feature in this line, so no node |
| `DATASET_HOME_ORDER` | `home_newest`, `home_most_items`, `home_most_rated` (alternative) | `home_most_rated => rating` |
| `DATASET_PUBLISH_POLICY` | `publish_open`, `publish_verified`, `publish_curated` (alternative) | `publish_curated => curation` |
| `HUBFILE_FILE_EXTENSIONS` | `generic_files`, in `tipo_artefacto` (working copy) | A hub without `uvl` names its extensions, or takes no file and is refused |

A product that mails its errors without mail, asks for the best rated
datasets first without rating, runs a curated hub without curation, or
protects a sign-up it does not have, does not validate. A CLI that does not
read these nodes (up to 1.39) leaves them at 0, which makes every product
with captcha or observability unsatisfiable under this model, so the CLI is
released before a model with such nodes is published.

## Constraints

Most constraints put a feature after the one it imports or extends, since the
load order and the import check read the constraints alone. The children of
the concrete parents repeat what the tree says for the same reason.

| Constraint | Why |
|---|---|
| `theme => settings`, `session_redis => redis`, `mailhog => mail` | The feature reads what the other one sets; mailhog overrides the SMTP settings mail injects, so it loads after mail |
| `admin => auth`, `audit => auth`, `legacy_urls => auth`, `autodeploy => admin`, `autodeploy => auth` | Their screens are for administrators; audit also keeps auth's account events |
| `profile => auth`, `academic_profile => profile`, `signup => auth`, `reset => auth`, `reset => mail`, `confirmemail => auth`, `confirmemail => mail`, `identities => auth`, `identities => profile` | The identity features build on auth, and the two that mail on mail |
| `orcid`, `github` `=> auth`, `=> identities`, `=> profile`; `recaptcha`, `cloudflare` `=> captcha`, `=> settings`; `captcha_image => captcha` | The children import their concrete parent; recaptcha and cloudflare keep their keys in the settings store, edited at `/admin/captcha` |
| `apikeys => auth`, `dataset => auth` | Tokens and datasets belong to accounts |
| `dataset_api => apikeys`, `dataset_api => auth`, `dataset_api => dataset` | The REST API takes apikeys' tokens and serves what dataset holds, so it loads after both. Version 9 had `dataset => apikeys` instead, while dataset carried the API |
| `hubfile => auth`, `hubfile => dataset`, `uvl => auth`, `uvl => dataset`, `uvl => hubfile` | uvl extends hubfile's `Hubfile` and asks dataset who may read a model (its access policy) |
| `zenodo => auth`, `zenodo => dataset`, `local_publication => dataset`, `curation => auth`, `curation => dataset` | They implement dataset's interfaces (`DepositionProvider`, `PublicationReviewer`), and curation withdraws through dataset's services |
| `explore => dataset`, `explore => hubfile`, `search => elasticsearch` | The index holds datasets and their files. Version 9 also had `explore => elasticsearch`, which explore 0.7.0 no longer needs |
| `statistics => dataset`, `citation => dataset`, `rating => auth`, `rating => dataset` | They count, cite and rate datasets; citation fills the slots of dataset's page |
| `factlabel => hubfile`, `factlabel => dataset` | factlabel reads the models' files and fills statistics' corpus panels from the datasets |
| `media => auth`, `team => media` | team draws media's images |

A feature that asks for a change of the line ships it as
`docs/openhubs_spl.uvl.patch` in its own repository (citation's adds
`citation => auth`, for its limit on the costly answers), applied here once
its release is out.

## The products

**uvlhub_splent**, uvlhub 3.0, selects every platform feature, with its
sessions on Redis and `mailhog` and `phpmyadmin` in its `features_dev` only;
every identity feature, with `captcha_image` as its captcha; `zenodo` as its
provider; `uvl` with `factlabel` and `generator`; curation, legacy_urls,
apidocs, rating, explore (on Elasticsearch), statistics and citation, but
neither `search` nor, yet, `dataset_api`; and `team` and `media` of the site.
It decides these parameters:

| Parameter | uvlhub's value |
|---|---|
| `DATASET_HOME_ORDER` | `items`, the datasets with the most UVL models first |
| `DATASET_PUBLISH_POLICY` | `curated`, so it installs `curation` |
| `CAPTCHA_PROTECTED_FORMS` | `["signup"]`, with `captcha_image` |
| `OBSERVABILITY_BACKEND` | `glitchtip` |
| `OBSERVABILITY_ALERT_CHANNELS` | `["email", "matrix"]` |

**filehub_splent** keeps the core and leaves the UVL layer and Zenodo out:
sessions on the filesystem, no redis, no elasticsearch (explore searches the
database), `local_publication` as its only provider, and `generic_files`
selected by `HUBFILE_FILE_EXTENSIONS = ["*"]`, with dataset_api, statistics
and citation. It decides `DATASET_PUBLISH_POLICY = "verified"` and keeps the
newest datasets first. Its README says what deriving it found.

Each product's `pyproject.toml` is the reference for its exact selection and
pins, and `product:validate` passes its seven phases on both against the
working copy.

## The features, by group

| Group | Feature | What it is |
|---|---|---|
| plataforma | `theme`, `settings`, `public` | The public and admin shells with their design tokens, the key-value settings the panel edits, and the home page. Mandatory |
| | `session_filesystem`, `session_redis` | Where the sessions are kept, one of the two |
| | `admin` | The generic administration panel of every model |
| | `mail` | Mail over SMTP for every other feature, with an outbox, retries and held mails |
| | `redis`, `elasticsearch`, `nginx` | The servers: Redis with a database each for sessions, tasks and caches, a secured Elasticsearch, and the reverse proxy |
| | `autodeploy` | Follows a registry image channel and redeploys the product, with a backup, a health check and a rollback |
| | `backup` | Encrypted backups of the database and the files, off the host, with a restore drill |
| | `observability` | Errors to GlitchTip, Sentry or mail, and alerts by mail, Matrix or Telegram |
| | `audit` | The append-only audit trail the framework's `record_event` writes to |
| | `analytics` | Cookieless visit counts, Plausible or Matomo |
| | `mailhog`, `phpmyadmin` | A mail trap and a database screen, for development only |
| identidad | `auth` | Accounts, sign-in, sessions, the password policy and My account. Mandatory |
| | `profile`, `academic_profile` | The name of every account, and an affiliation on top |
| | `signup`, `reset`, `confirmemail` | Sign-up, password reset, and the confirmation of an address |
| | `identities`, `orcid`, `github` | The accounts of sign-in providers, and the two providers |
| | `captcha` | The captcha every form shares, with its providers `captcha_image`, `recaptcha` and `cloudflare` |
| | `apikeys` | API tokens, the scopes features register, and their lifecycle |
| repositorio | `dataset` | Datasets: their lifecycle, access policy, authors, versions and publication. Mandatory |
| | `hubfile` | The files of a dataset, stored by key, with upload sessions and a registry of file types. Mandatory |
| | `zenodo`, `local_publication` | The publication providers: a DOI on Zenodo, or an identifier of the hub's own. One at least |
| | `uvl` | The UVL model as a file type, with `factlabel` and `generator` on top |
| | `generic_files` | No package: hubfile's generic file type, when `HUBFILE_FILE_EXTENSIONS` names extensions |
| | `dataset_api` | The REST API of the datasets and their files: scopes per kind of call, public reads, tokens limited to some datasets, versioned schemas |
| | `curation` | The review queue of a curated hub |
| | `legacy_urls` | The addresses a hub used to answer, as redirects or gone answers |
| | `explore` | The search page and API, on Elasticsearch or the database, over a registry of facets |
| | `search` | Product-wide search over what the installed features declare searchable |
| | `statistics` | The dashboard, whose figures the features of a kind of hub fill in |
| | `citation` | How a dataset is cited and described, in every format, and the hub's own Cite us |
| | `rating`, `apidocs` | Votes on datasets, and the OpenAPI document of the product's routes |
| sitio | `team`, `media`, `legal`, `about` | The pages a hub may add about itself |

Each feature's README, in its repository on
[git.splent.io](https://git.splent.io/splent-io), is its full reference, and
the marketplace shows its contract.

## Retired features

A retired feature keeps its last release for the products that pin it, and
gets no other one.

| Retired | Last release | Use instead |
|---|---|---|
| `featuremodel` | 0.4.0 | `uvl`, which keeps its table and its migration revision, so a product moves over without migrating again |
| `flamapy` | 0.3.0 | `uvl`, which serves the same `/flamapy/to_*` routes |
| `auth_uvlhub`, `apikeys_uvlhub`, `profile_uvlhub`, `public_uvlhub`, `recaptcha_uvlhub`, `reset_uvlhub`, `signup_uvlhub`, `team_uvlhub` | never released | The base feature, with what only uvlhub wants in uvlhub's own templates and `[tool.splent.config]`. The image captcha is `captcha` with `captcha_image` |

A feature is named for what it does, never for a product, so
`feature:create` and `feature:refine` refuse such a name and
`product:validate` warns about one a product still has.

## Changing the model

The model is edited in its working copy, from a detached workspace
(`splent product:deselect`) or with an empty `SPLENT_APP=` for one command,
and checked against a product before it is published, either with
`product:validate --model <candidate.uvl>` or by pointing `WORKING_DIR` at a
copy of the workspace whose `splent_spl_openhubs/` holds the candidate and
running `product:validate --only config` there, which leaves every
product's working copy as it is. It is published as a new version through
the marketplace with `splent spl:publish`, which updates `metadata.toml`.
Products move to a new version with `splent spl:pin`, and
`splent spl:outdated` lists those that have not.

The commits of this repository number the changes of the model in their
subjects ("Version 15: explore searches without Elasticsearch"), and one
whose subject reads "Version 9: published (change 12: ...)" records a
publication: the published versions are numbered apart, in `metadata.toml`
and on UVLHub.
