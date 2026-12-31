# Pacchetto linguistico italiano per [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/italian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/italian)
[![License](https://img.shields.io/packagist/l/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian/stats)

Traduzioni in italiano per Flarum e le estensioni più diffuse ([elenco completo](#stato-delle-traduzioni)). Richiede Flarum <!-- flarum-version-start -->`1.0.0`<!-- flarum-version-stop --> o versioni successive.

[Read in English](https://github.com/flarum-lang/italian/blob/main/README.md)

<!-- flarum-lines-start -->

Stai visualizzando il pacchetto linguistico per **Flarum 1.x**. Puoi controllare quale versione usa il tuo forum nella dashboard del pannello di amministrazione.

Il tuo forum usa Flarum 2.x? [Vai al pacchetto linguistico per Flarum 2.x](https://github.com/flarum-lang/italian/tree/2.x).

<!-- flarum-lines-stop -->


## Tradurre

**[Traduci in italiano su Weblate](https://weblate.rob006.net/languages/it/flarum/)**

Le traduzioni vengono fatte su Weblate: non serve saper programmare né conoscere Git. Puoi anche aprire una pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (branch `master`, cartella `translations/it/`). Non modificare i file di traduzione in questo repository: sono generati automaticamente e le tue modifiche verrebbero sovrascritte.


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

Dopo un aggiornamento con Extension Manager, svuota la cache dal pannello di amministrazione: apri il menu *Strumenti* (*Tools*) nella dashboard e seleziona *Pulisci cache* (*Clear Cache*).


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
| [Core](https://github.com/flarum/flarum-core) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/it/) |
| Validation | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/it/) |

### Estensioni ufficiali

<!-- flarum-extensions-list-start -->

| Estensione | Stato |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/it/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/it/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/it/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/it/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/it/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/it/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/it/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/it/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/it/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/it/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/it/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/it/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/it/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/it/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/it/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/it/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/it/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/it/) |

<!-- flarum-extensions-list-stop -->

### Estensioni di Friends of Flarum

<!-- fof-extensions-list-start -->

| Estensione | Stato |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-amazon-affiliation/it/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/it/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ban-ips/it/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-best-answer/it/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-blog/it/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-bookmarks/it/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/it/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-categories/it/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-cookie-consent/it/) |
| [`fof/custom-footer`](https://github.com/FriendsOfFlarum/custom-footer) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-custom-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-custom-footer/it/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-group/it/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-user-preferences/it/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-language/it/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-templates/it/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-thumbnail/it/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-views/it/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-disposable-emails/it/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-doorman/it/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-drafts/it/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-filter/it/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-follow-tags/it/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-formatting/it/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-statistics-widget/it/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-stats-widget/it/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-frontpage/it/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-gamification/it/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-geoip/it/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-github-sponsors/it/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-html-errors/it/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ignore-users/it/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-impersonate/it/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-linguist/it/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-links/it/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-mason/it/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-masquerade/it/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-merge-discussions/it/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-notes/it/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-warnings/it/) |
| [`fof/nightmode`](https://github.com/FriendsOfFlarum/nightmode) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-nightmode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-nightmode/it/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-oauth/it/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pages/it/) |
| [`fof/passport`](https://github.com/FriendsOfFlarum/passport) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-passport/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-passport/it/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/it/) |
| [`fof/pretty-mail`](https://github.com/FriendsOfFlarum/pretty-mail) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-pretty-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pretty-mail/it/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-prevent-necrobumping/it/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pwned-passwords/it/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-reactions/it/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-recaptcha/it/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-secure-https/it/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sentry/it/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-share-social/it/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sitemap/it/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-socialprofile/it/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-split/it/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-subscribed/it/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-synopsis/it/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-terms/it/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/it/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/it/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-directory/it/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-username-request/it/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-webhooks/it/) |

<!-- fof-extensions-list-stop -->

### Estensioni della comunità

<!-- various-extensions-list-start -->

| Estensione | Stato |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-lscache/it/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/it/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-my-tags/it/) |
| [`akr/chevereto`](https://github.com/AKR-Developers/flarum-chevereto) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/akr-chevereto/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/akr-chevereto/it/) |
| [`annonny/flarum-dice`](https://github.com/mizhiyugan529/flarum-dice) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/annonny-dice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/annonny-dice/it/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/antoinefr-money/it/) |
| [`archlinux-de/flarum-click-image`](https://github.com/archlinux-de/flarum-click-image) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/archlinux-de-click-image/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/archlinux-de-click-image/it/) |
| [`askvortsov/flarum-article-series`](https://github.com/askvortsov1/flarum-article-series) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/askvortsov-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-article-series/it/) |
| [`askvortsov/flarum-auto-moderator`](https://github.com/askvortsov1/flarum-automod) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/askvortsov-auto-moderator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-auto-moderator/it/) |
| [`askvortsov/flarum-help-tags`](https://github.com/askvortsov1/flarum-help-tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/askvortsov-help-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-help-tags/it/) |
| [`askvortsov/flarum-markdown-tables`](https://github.com/askvortsov1/flarum-markdown-tables) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/askvortsov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-markdown-tables/it/) |
| [`askvortsov/flarum-pwa`](https://github.com/askvortsov1/flarum-pwa) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/askvortsov-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-pwa/it/) |
| [`askvortsov/flarum-rich-text`](https://github.com/askvortsov1/flarum-rich-text) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/askvortsov-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-rich-text/it/) |
| [`askvortsov/flarum-saml`](https://github.com/askvortsov1/flarum-saml) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/askvortsov-saml/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-saml/it/) |
| [`blessing/flarum-oauth-client`](https://github.com/bs-community/flarum-oauth-client) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blessing-oauth-client/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blessing-oauth-client/it/) |
| [`blomstra/conversations`](https://github.com/blomstra/flarum-ext-conversations) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-conversations/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-conversations/it/) |
| [`blomstra/database-queue`](https://github.com/blomstra/flarum-ext-database-queue) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-database-queue/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-database-queue/it/) |
| [`blomstra/flag-duplicates`](https://github.com/blomstra/flarum-ext-flag-duplicate) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-flag-duplicates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-flag-duplicates/it/) |
| [`blomstra/fontawesome`](https://github.com/blomstra/flarum-ext-fontawesome) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-fontawesome/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-fontawesome/it/) |
| [`blomstra/mark-unread`](https://github.com/blomstra/flarum-ext-mark-unread) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-mark-unread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-mark-unread/it/) |
| [`blomstra/oauth-apple`](https://github.com/blomstra/flarum-ext-oauth-apple) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-oauth-apple/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-oauth-apple/it/) |
| [`blomstra/oauth-slack`](https://github.com/blomstra/flarum-ext-oauth-slack) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-oauth-slack/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-oauth-slack/it/) |
| [`blomstra/s3-assets`](https://github.com/blomstra/flarum-ext-s3-assets) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-s3-assets/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-s3-assets/it/) |
| [`blomstra/search`](https://github.com/blomstra/flarum-ext-search) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-search/it/) |
| [`blomstra/secondary-tags-toggler`](https://github.com/blomstra/flarum-ext-secondary-tags-toggler) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-secondary-tags-toggler/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-secondary-tags-toggler/it/) |
| [`blomstra/sort-order-toggle`](https://github.com/blomstra/flarum-ext-sort-order-toggle) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-sort-order-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-sort-order-toggle/it/) |
| [`blomstra/web3`](https://github.com/blomstra/flarum-ext-web3) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-web3/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-web3/it/) |
| [`blomstra/welcome-login`](https://github.com/blomstra/flarum-ext-welcome-login) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-welcome-login/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-welcome-login/it/) |
| [`blt950/oauth-generic`](https://github.com/blt950/flarum-ext-oauth-generic) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blt950-oauth-generic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blt950-oauth-generic/it/) |
| [`cadiducho/bbcode`](https://github.com/EdorasMinecraft/BBcode) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/cadiducho-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cadiducho-bbcode/it/) |
| [`cccyun/flarum-clogin-oauth`](https://github.com/netcccyun/flarum-clogin-oauth) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/cccyun-clogin-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cccyun-clogin-oauth/it/) |
| [`clarkwinkelmann/catch-the-fish`](https://github.com/clarkwinkelmann/catch-the-fish) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-catch-the-fish/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-catch-the-fish/it/) |
| [`clarkwinkelmann/flarum-ext-anonymous-posting`](https://github.com/clarkwinkelmann/flarum-ext-anonymous-posting) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-anonymous-posting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-anonymous-posting/it/) |
| [`clarkwinkelmann/flarum-ext-author-change`](https://github.com/clarkwinkelmann/flarum-ext-author-change) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-author-change/it/) |
| [`clarkwinkelmann/flarum-ext-clippy`](https://github.com/clarkwinkelmann/flarum-ext-clippy) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-clippy/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-clippy/it/) |
| [`clarkwinkelmann/flarum-ext-collapsible-posts`](https://github.com/clarkwinkelmann/flarum-ext-collapsible-posts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-collapsible-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-collapsible-posts/it/) |
| [`clarkwinkelmann/flarum-ext-colorful-borders`](https://github.com/clarkwinkelmann/flarum-ext-colorful-borders) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-colorful-borders/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-colorful-borders/it/) |
| [`clarkwinkelmann/flarum-ext-composer-page`](https://github.com/clarkwinkelmann/flarum-ext-composer-page) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-composer-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-composer-page/it/) |
| [`clarkwinkelmann/flarum-ext-create-user-modal`](https://github.com/clarkwinkelmann/flarum-ext-create-user-modal) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-create-user-modal/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-create-user-modal/it/) |
| [`clarkwinkelmann/flarum-ext-default-image-alt`](https://github.com/clarkwinkelmann/flarum-ext-default-image-alt) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-default-image-alt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-default-image-alt/it/) |
| [`clarkwinkelmann/flarum-ext-discussion-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-discussion-bookmarks) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-discussion-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-discussion-bookmarks/it/) |
| [`clarkwinkelmann/flarum-ext-email-as-display-name`](https://github.com/clarkwinkelmann/flarum-ext-email-as-display-name) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-email-as-display-name/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-as-display-name/it/) |
| [`clarkwinkelmann/flarum-ext-email-whitelist`](https://github.com/clarkwinkelmann/flarum-ext-email-whitelist) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-email-whitelist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-whitelist/it/) |
| [`clarkwinkelmann/flarum-ext-emojionearea`](https://github.com/clarkwinkelmann/flarum-ext-emojionearea) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-emojionearea/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-emojionearea/it/) |
| [`clarkwinkelmann/flarum-ext-external-email-validation`](https://github.com/clarkwinkelmann/flarum-ext-external-email-validation) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-external-email-validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-external-email-validation/it/) |
| [`clarkwinkelmann/flarum-ext-featured-discussions`](https://github.com/clarkwinkelmann/flarum-ext-featured-discussions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-featured-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-featured-discussions/it/) |
| [`clarkwinkelmann/flarum-ext-first-post-approval`](https://github.com/clarkwinkelmann/flarum-ext-first-post-approval) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-first-post-approval/it/) |
| [`clarkwinkelmann/flarum-ext-follow-tags-prompt`](https://github.com/clarkwinkelmann/flarum-ext-follow-tags-prompt) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-follow-tags-prompt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-follow-tags-prompt/it/) |
| [`clarkwinkelmann/flarum-ext-formatted-banner`](https://github.com/clarkwinkelmann/flarum-ext-formatted-banner) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-formatted-banner/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-formatted-banner/it/) |
| [`clarkwinkelmann/flarum-ext-group-invitation`](https://github.com/clarkwinkelmann/flarum-ext-group-invitation) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-group-invitation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-invitation/it/) |
| [`clarkwinkelmann/flarum-ext-group-list`](https://github.com/clarkwinkelmann/flarum-ext-group-list) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-group-list/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-list/it/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-likes-received/it/) |
| [`clarkwinkelmann/flarum-ext-mass-actions`](https://github.com/clarkwinkelmann/flarum-ext-mass-actions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-mass-actions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-mass-actions/it/) |
| [`clarkwinkelmann/flarum-ext-passwordless`](https://github.com/clarkwinkelmann/flarum-ext-passwordless) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-passwordless/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-passwordless/it/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-popular-discussion-badge/it/) |
| [`clarkwinkelmann/flarum-ext-post-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-post-bookmarks) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-post-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-bookmarks/it/) |
| [`clarkwinkelmann/flarum-ext-post-permissions`](https://github.com/clarkwinkelmann/flarum-ext-post-permissions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-post-permissions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-permissions/it/) |
| [`clarkwinkelmann/flarum-ext-predefined-avatars`](https://github.com/clarkwinkelmann/flarum-ext-predefined-avatars) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-predefined-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-predefined-avatars/it/) |
| [`clarkwinkelmann/flarum-ext-roll-die`](https://github.com/clarkwinkelmann/flarum-ext-roll-die) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-roll-die/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-roll-die/it/) |
| [`clarkwinkelmann/flarum-ext-scratchpad`](https://github.com/clarkwinkelmann/flarum-ext-scratchpad) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-scratchpad/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-scratchpad/it/) |
| [`clarkwinkelmann/flarum-ext-see-past-first-post`](https://github.com/clarkwinkelmann/flarum-ext-see-past-first-post) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-see-past-first-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-see-past-first-post/it/) |
| [`clarkwinkelmann/flarum-ext-shadow-ban`](https://github.com/clarkwinkelmann/flarum-ext-shadow-ban) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-shadow-ban/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-shadow-ban/it/) |
| [`clarkwinkelmann/flarum-ext-status`](https://github.com/clarkwinkelmann/flarum-ext-status) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-status/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-status/it/) |
| [`clarkwinkelmann/flarum-ext-translation-inspector`](https://github.com/clarkwinkelmann/flarum-ext-translation-inspector) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-translation-inspector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-translation-inspector/it/) |
| [`clarkwinkelmann/flarum-ext-username-blacklist`](https://github.com/clarkwinkelmann/flarum-ext-username-blacklist) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-username-blacklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-username-blacklist/it/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-who-read/it/) |
| [`club-1/flarum-ext-cross-references`](https://github.com/club-1/flarum-ext-cross-references) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/club-1-cross-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/club-1-cross-references/it/) |
| [`datlechin/flarum-add-like-controls`](https://github.com/datlechin/flarum-add-like-controls) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-add-like-controls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-add-like-controls/it/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-birthdays/it/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-copy-links/it/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-discussion-overview/it/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-keyboard-shortcuts/it/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-link-preview/it/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-posted-on/it/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-pronouns/it/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-scroll-buttons/it/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-signup-button/it/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-silent-edit/it/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-tag-passwords/it/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-title-length/it/) |
| [`davwheat/custom-sidenav-links`](https://github.com/davwheat/flarum-ext-custom-sidenav-links) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/davwheat-custom-sidenav-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-custom-sidenav-links/it/) |
| [`davwheat/flarum-ext-ads`](https://github.com/davwheat/flarum-ext-ads) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/davwheat-ads/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-ads/it/) |
| [`davwheat/flarum-ext-share`](https://github.com/davwheat/flarum-ext-share) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/davwheat-share/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-share/it/) |
| [`dem13n/discussion-cards`](https://github.com/Dem13n/discussion-cards) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/dem13n-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-discussion-cards/it/) |
| [`dem13n/topic-starter-label`](https://github.com/Dem13n/topic-starter-label) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/dem13n-topic-starter-label/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-topic-starter-label/it/) |
| [`ffans/clipboardjs`](https://github.com/FFans/clipboardjs) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ffans-clipboardjs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ffans-clipboardjs/it/) |
| [`flamarkt/taxonomies`](https://github.com/flamarkt/taxonomies) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flamarkt-taxonomies/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-taxonomies/it/) |
| [`flarumite/simple-spoilers`](https://github.com/flarumite/simple-spoilers) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flarumite-simple-spoilers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarumite-simple-spoilers/it/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flectar-turnstile/it/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-author-filter/it/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-password-strength/it/) |
| [`gtdxyz/flarum-ext-badges`](https://github.com/daocatt/flarum-ext-badges) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/gtdxyz-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-badges/it/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-leaderboard/it/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-notificationhub/it/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-follow-users/it/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-gravatar/it/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-html-head/it/) |
| [`ianm/level-ranks`](https://github.com/imorland/level-ranks) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ianm-level-ranks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-level-ranks/it/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-amazon/it/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-twitch/it/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-online-guests/it/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/import-ai-webhook-notification/it/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/jslirola-login2seeplus/it/) |
| [`justoverclock/auto-post-count-badge`](https://github.com/justoverclockl/auto-post-count-badge) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-auto-post-count-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-auto-post-count-badge/it/) |
| [`justoverclock/be-active-user-indicator`](https://github.com/justoverclockl/active-user-indicator) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-be-active-user-indicator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-be-active-user-indicator/it/) |
| [`justoverclock/best-answer-badge`](https://github.com/justoverclockl/best-answer-badge) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-best-answer-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-best-answer-badge/it/) |
| [`justoverclock/broken-links-checker`](https://github.com/justoverclockl/broken-links-checker) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-broken-links-checker/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-broken-links-checker/it/) |
| [`justoverclock/check-duplicate-discussions`](https://github.com/justoverclockl/check-duplicate-discussions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-check-duplicate-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-check-duplicate-discussions/it/) |
| [`justoverclock/composer-autocomplete`](https://github.com/justoverclockl/composer-autocomplete) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-composer-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-composer-autocomplete/it/) |
| [`justoverclock/country-flags`](https://github.com/justoverclockl/country-flags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-country-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-country-flags/it/) |
| [`justoverclock/custom-header`](https://github.com/justoverclockl/custom-header) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-custom-header/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-header/it/) |
| [`justoverclock/custom-html-widget`](https://github.com/justoverclockl/custom-html-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-custom-html-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-html-widget/it/) |
| [`justoverclock/discussion-info`](https://github.com/justoverclockl/discussions-info) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-discussion-info/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-info/it/) |
| [`justoverclock/edit-posts`](https://github.com/justoverclockl/edit-posts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-edit-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-edit-posts/it/) |
| [`justoverclock/events-countdown`](https://github.com/justoverclockl/events-countdown) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-events-countdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-events-countdown/it/) |
| [`justoverclock/feautured-discussions-widget`](https://github.com/justoverclockl/feautured-discussions-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-feautured-discussions-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feautured-discussions-widget/it/) |
| [`justoverclock/first-visit-indexpage`](https://github.com/justoverclockl/first-visit-indexpage) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-first-visit-indexpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-first-visit-indexpage/it/) |
| [`justoverclock/first-visit-popup`](https://github.com/justoverclockl/first-visit-popup) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-first-visit-popup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-first-visit-popup/it/) |
| [`justoverclock/flachat`](https://github.com/justoverclockl/flachat) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-flachat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-flachat/it/) |
| [`justoverclock/flarum-ext-dontgoaway`](https://github.com/justoverclockl/flarum-ext-dontgoaway) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-dontgoaway/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-dontgoaway/it/) |
| [`justoverclock/flarum-ext-feedback`](https://github.com/justoverclockl/flarum-ext-feedback) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-feedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feedback/it/) |
| [`justoverclock/flarum-ext-guestengagement`](https://github.com/justoverclockl/flarum-ext-guestengagement) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-guestengagement/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-guestengagement/it/) |
| [`justoverclock/flarum-ext-hashtag`](https://github.com/justoverclockl/flarum-ext-hashtag) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-hashtag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hashtag/it/) |
| [`justoverclock/flarum-ext-infocards`](https://github.com/justoverclockl/flarum-ext-infocards) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-infocards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-infocards/it/) |
| [`justoverclock/flarum-ext-keywords`](https://github.com/justoverclockl/flarum-ext-keywords) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-keywords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-keywords/it/) |
| [`justoverclock/flarum-ext-purify`](https://github.com/justoverclockl/flarum-ext-purify) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-purify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-purify/it/) |
| [`justoverclock/flarum-ext-pwgen`](https://github.com/justoverclockl/flarum-ext-pwgen) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-pwgen/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-pwgen/it/) |
| [`justoverclock/flarum-ext-realtimecode`](https://github.com/justoverclockl/flarum-ext-realtimecode) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-realtimecode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-realtimecode/it/) |
| [`justoverclock/flarum-ext-socialcards`](https://github.com/justoverclockl/flarum-ext-socialcards) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-socialcards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-socialcards/it/) |
| [`justoverclock/flarum-ext-toastme`](https://github.com/justoverclockl/flarum-ext-toastme) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-toastme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-toastme/it/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-welcomebox/it/) |
| [`justoverclock/geo-weather`](https://github.com/justoverclockl/geo-weather) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-geo-weather/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-geo-weather/it/) |
| [`justoverclock/header-slideshow`](https://github.com/justoverclockl/header-slideshow) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-header-slideshow/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-header-slideshow/it/) |
| [`justoverclock/hot-discussions`](https://github.com/justoverclockl/hot-discussions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-hot-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions/it/) |
| [`justoverclock/hot-discussions-cards`](https://github.com/justoverclockl/hot-discussions-cards) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-hot-discussions-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions-cards/it/) |
| [`justoverclock/igdb-api`](https://github.com/justoverclockl/igdb-api) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-igdb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-igdb-api/it/) |
| [`justoverclock/imdb-api`](https://github.com/justoverclockl/imdb-api) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-imdb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-imdb-api/it/) |
| [`justoverclock/last-post-useravatar`](https://github.com/justoverclockl/last-post-useravatar) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-last-post-useravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-post-useravatar/it/) |
| [`justoverclock/last-registered-users`](https://github.com/justoverclockl/last-registered-users) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-last-registered-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-registered-users/it/) |
| [`justoverclock/last-tweet`](https://github.com/justoverclockl/last-tweet) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-last-tweet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-tweet/it/) |
| [`justoverclock/last-users-posts`](https://github.com/justoverclockl/last-users-posts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-last-users-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-users-posts/it/) |
| [`justoverclock/og-meta-tag`](https://github.com/justoverclockl/og-meta-tag) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-og-meta-tag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-og-meta-tag/it/) |
| [`justoverclock/popular-tags`](https://github.com/justoverclockl/popular-tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-popular-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-popular-tags/it/) |
| [`justoverclock/staff-members-widget`](https://github.com/justoverclockl/staff-member-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-staff-members-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-staff-members-widget/it/) |
| [`justoverclock/theaudiodb-api`](https://github.com/justoverclockl/theaudiodb-api) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-theaudiodb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-theaudiodb-api/it/) |
| [`justoverclock/user-pc-specs`](https://github.com/justoverclockl/user-pc-specs) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-user-pc-specs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-pc-specs/it/) |
| [`justoverclock/user-statistics`](https://github.com/justoverclockl/user-statistics) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-user-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-statistics/it/) |
| [`justoverclock/users-map-location`](https://github.com/justoverclockl/users-map-location) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-users-map-location/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-users-map-location/it/) |
| [`justoverclock/youtube-video-feed`](https://github.com/justoverclockl/youtube-video-feed) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-youtube-video-feed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-youtube-video-feed/it/) |
| [`katosdev/signature`](https://github.com/katosdev/signature) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/katosdev-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/katosdev-signature/it/) |
| [`malago/flarum-ads`](https://github.com/malago86/flarum-ads) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/malago-ads/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-ads/it/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-discussion-views/it/) |
| [`miniflar/admin-notepad-widget`](https://github.com/miniflar/admin-notepad-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/miniflar-admin-notepad-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-admin-notepad-widget/it/) |
| [`miniflar/sidenav-download-button`](https://github.com/miniflar/sidenav-download-button) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/miniflar-sidenav-download-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-sidenav-download-button/it/) |
| [`miniflar/top-like-givers-widget`](https://github.com/miniflar/top-like-givers-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/miniflar-top-like-givers-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-top-like-givers-widget/it/) |
| [`nearata/flarum-ext-cakeday`](https://github.com/Nearata/flarum-ext-cakeday) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/nearata-cakeday/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-cakeday/it/) |
| [`nearata/flarum-ext-dsts`](https://github.com/Nearata/flarum-ext-dsts) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/nearata-dsts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-dsts/it/) |
| [`nearata/flarum-ext-embed-twitch`](https://github.com/Nearata/flarum-ext-embed-twitch) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/nearata-embed-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-embed-twitch/it/) |
| [`nearata/flarum-ext-embed-video`](https://github.com/Nearata/flarum-ext-embed-video) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/nearata-embed-video/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-embed-video/it/) |
| [`nearata/flarum-ext-minecraft-avatars`](https://github.com/Nearata/flarum-ext-minecraft-avatars) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/nearata-minecraft-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-minecraft-avatars/it/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/it/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-hcaptcha/it/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-github-milestone/it/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-private-facade/it/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-profile-cover/it/) |
| [`therealsujitk/flarum-ext-gifs`](https://github.com/therealsujitk/flarum-ext-gifs) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/therealsujitk-gifs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/therealsujitk-gifs/it/) |
| [`webbinaro/flarum-affiliator`](https://github.com/eddiewebb/flarum-affiliator) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/webbinaro-affiliator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-affiliator/it/) |
| [`webbinaro/flarum-age-check`](https://github.com/eddiewebb/flarum-age-check) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/webbinaro-age-check/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-age-check/it/) |
| [`webbinaro/flarum-calendar`](https://github.com/eddiewebb/flarum-calendar) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/webbinaro-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-calendar/it/) |

<!-- various-extensions-list-stop -->

### Estensioni premium

<!-- premium-extensions-list-start -->

| Estensione | Stato |
| --- | --- |
| [`blomstra/payments`](https://flarum.org/extension/blomstra/payments) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-payments/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-payments/it/) |
| [`blomstra/readme`](https://flarum.org/extension/blomstra/readme) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-readme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-readme/it/) |
| [`blomstra/realtime`](https://flarum.org/extension/blomstra/realtime) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/blomstra-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-realtime/it/) |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-backup/it/) |
| [`davwheat/virtual-authors`](https://flarum.org/extension/davwheat/virtual-authors) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/davwheat-virtual-authors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-virtual-authors/it/) |
| [`glowingblue/localizd`](https://flarum.org/extension/glowingblue/localizd) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/glowingblue-localizd/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-localizd/it/) |
| [`ianm/translate`](https://flarum.org/extension/ianm/translate) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/ianm-translate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-translate/it/) |
| [`justoverclock/auto-post-badge-pro`](https://flarum.org/extension/justoverclock/auto-post-badge-pro) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-auto-post-badge-pro/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-auto-post-badge-pro/it/) |
| [`justoverclock/discord-widget`](https://flarum.org/extension/justoverclock/discord-widget) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-discord-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discord-widget/it/) |
| [`justoverclock/discussion-tags`](https://flarum.org/extension/justoverclock/discussion-tags) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-discussion-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-tags/it/) |
| [`justoverclock/export-post-to-pdf`](https://flarum.org/extension/justoverclock/export-post-to-pdf) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-export-post-to-pdf/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-export-post-to-pdf/it/) |
| [`justoverclock/frontend-blog`](https://flarum.org/extension/justoverclock/frontend-blog) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-frontend-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-frontend-blog/it/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-related-discussions/it/) |
| [`justoverclock/reputation-score`](https://flarum.org/extension/justoverclock/reputation-score) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-reputation-score/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-reputation-score/it/) |
| [`justoverclock/steam-api`](https://flarum.org/extension/justoverclock/steam-api) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-steam-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-steam-api/it/) |
| [`justoverclock/website-live-screenshot`](https://flarum.org/extension/justoverclock/website-live-screenshot) | [![Stato della traduzione](https://weblate.rob006.net/widgets/flarum/it/justoverclock-website-live-screenshot/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-website-live-screenshot/it/) |

<!-- premium-extensions-list-stop -->


## Riconoscimenti

Questo pacchetto linguistico fa parte del [collettivo di traduzione di Flarum](https://github.com/rob006-software/flarum-translations).

Le traduzioni delle date provengono da [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/it.js).
