# Pacchetto linguistico italiano per [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/italian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/italian)
[![License](https://img.shields.io/packagist/l/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian/stats)

Traduzioni in italiano per Flarum e le estensioni più diffuse ([elenco completo](#stato-delle-traduzioni)). Richiede Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> o versioni successive.

[Read in English](https://github.com/flarum-lang/italian/blob/2.x/README.md)

<!-- flarum-lines-start -->

Stai visualizzando il pacchetto linguistico per **Flarum 2.x**. Puoi controllare quale versione usa il tuo forum nella dashboard del pannello di amministrazione.

Il tuo forum usa Flarum 1.x? [Vai al pacchetto linguistico per Flarum 1.x](https://github.com/flarum-lang/italian/tree/main).

<!-- flarum-lines-stop -->


## Tradurre

**[Traduci in italiano su Weblate](https://weblate.rob006.net/languages/it/flarum2/)**

Le traduzioni vengono fatte su Weblate: non serve saper programmare né conoscere Git. Puoi anche aprire una pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (branch `flarum2`, cartella `translations/it/`). Non modificare i file di traduzione in questo repository: sono generati automaticamente e le tue modifiche verrebbero sovrascritte.


## Manutentori

<!-- maintainers-start -->

Questo pacchetto linguistico è curato da [@justoverclockl](https://github.com/justoverclockl). Le nuove versioni vengono pubblicate dopo l'approvazione di un manutentore, oppure automaticamente dopo circa una settimana se nessuno risponde.

<!-- maintainers-stop -->


## Installazione

Con [Composer](https://getcomposer.org/), nella cartella del tuo forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/italian:*"
```

<!-- install-command-stop -->

Con [Extension Manager](https://github.com/flarum/extension-manager): cerca `flarum-lang/italian` nel pannello di amministrazione e installalo.

Poi attiva il pacchetto linguistico nel pannello di amministrazione. Puoi impostarlo come lingua predefinita nella pagina *Impostazioni di base* (*Basics*).


## Aggiornamento

```console
composer update flarum-lang/italian
php flarum cache:clear
```

Extension Manager svuota la cache da solo.


## Versione instabile

La versione instabile contiene le traduzioni più recenti, prima che vengano controllate e pubblicate. Installala con Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/italian:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Per tornare alle versioni stabili, esegui il comando della sezione [Installazione](#installazione) e svuota la cache.


## Problemi e suggerimenti

Segnalali su [GitHub](https://github.com/flarum-lang/italian/issues) o sul [forum](https://discuss.flarum.org/d/40192).


## Stato delle traduzioni

### Core di Flarum

| Componente | Stato |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/it/) |
| Validation | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/it/) |

### Estensioni ufficiali

<!-- flarum-extensions-list-start -->

| Estensione | Stato |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/it/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/it/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/it/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/it/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/it/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/it/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/it/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/it/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/it/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/it/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/it/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/it/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/it/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/it/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/it/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/it/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/it/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/it/) |

<!-- flarum-extensions-list-stop -->

### Estensioni di Friends of Flarum

<!-- fof-extensions-list-start -->

| Estensione | Stato |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/it/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/it/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/it/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/it/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/it/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-bookmarks/it/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/it/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/it/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/it/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/it/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/it/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/it/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/it/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/it/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/it/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/it/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/it/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/it/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/it/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/it/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/it/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/it/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-stats-widget/it/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/it/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/it/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/it/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/it/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/it/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/it/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/it/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/it/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/it/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/it/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/it/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/it/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/it/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/it/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/it/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/it/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/it/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/it/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/it/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/it/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/it/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/it/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/it/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/it/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/it/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/it/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/it/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/it/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/it/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/it/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/it/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/it/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/it/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/it/) |

<!-- fof-extensions-list-stop -->

### Estensioni della comunità

<!-- various-extensions-list-start -->

| Estensione | Stato |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/it/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/it/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/it/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/it/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/it/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/it/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/it/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/it/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/it/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/it/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-keyboard-shortcuts/it/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/it/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/it/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-pronouns/it/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/it/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/it/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/it/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-title-length/it/) |
| [`ernestdefoe/cadence`](https://github.com/ernestdefoe/cadence) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ernestdefoe-cadence/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-cadence/it/) |
| [`ernestdefoe/chronicle`](https://github.com/ernestdefoe/chronicle) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ernestdefoe-chronicle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-chronicle/it/) |
| [`ernestdefoe/digest-mail`](https://github.com/ernestdefoe/digest-mail) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ernestdefoe-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-digest-mail/it/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/it/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/it/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-leaderboard/it/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/it/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-private-profile/it/) |
| [`huseyinfiliz/rewind`](https://github.com/huseyinfiliz/rewind) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/huseyinfiliz-rewind/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-rewind/it/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/it/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-gravatar/it/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/it/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/it/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-twitch/it/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-online-guests/it/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/import-ai-webhook-notification/it/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/it/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/it/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/it/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/it/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/it/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/it/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/it/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/it/) |

<!-- various-extensions-list-stop -->

### Estensioni premium

<!-- premium-extensions-list-start -->

| Estensione | Stato |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/it/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum2/it/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-related-discussions/it/) |

<!-- premium-extensions-list-stop -->


## Riconoscimenti

Questo pacchetto linguistico fa parte del [collettivo di traduzione di Flarum](https://github.com/rob006-software/flarum-translations).

Le traduzioni delle date provengono da [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/it.js).
