# Italian language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/italian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/italian)
[![License](https://img.shields.io/packagist/l/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/italian)](https://packagist.org/packages/flarum-lang/italian/stats)

Italian translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`1.0.0`<!-- flarum-version-stop --> or newer.

[Leggi in italiano](https://github.com/flarum-lang/italian/blob/main/README-it.md)

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 1.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 2.x? [Go to the language pack for Flarum 2.x](https://github.com/flarum-lang/italian/tree/2.x).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Italian on Weblate](https://weblate.rob006.net/languages/it/flarum/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (`master` branch, `translations/it/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

This language pack is maintained by [@justoverclockl](https://github.com/justoverclockl). New versions are published after a maintainer approves them, or automatically after about a week if nobody responds.

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/italian:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/italian` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/italian
php flarum cache:clear
```

After updating with Extension Manager, clear the cache in the admin panel: open the *Tools* menu on the dashboard and select *Clear Cache*.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/italian:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/italian/issues) or on the [forum](https://discuss.flarum.org/d/40192).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/it/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/it/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/it/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/it/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/it/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/it/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/it/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/it/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/it/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/it/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/it/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/it/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/it/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/it/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/it/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/it/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/it/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/it/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/it/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/it/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-amazon-affiliation/it/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/it/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ban-ips/it/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-best-answer/it/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-blog/it/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-bookmarks/it/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/it/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-categories/it/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-cookie-consent/it/) |
| [`fof/custom-footer`](https://github.com/FriendsOfFlarum/custom-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-custom-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-custom-footer/it/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-group/it/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-user-preferences/it/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-language/it/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-templates/it/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-thumbnail/it/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-views/it/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-disposable-emails/it/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-doorman/it/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-drafts/it/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-filter/it/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-follow-tags/it/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-formatting/it/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-statistics-widget/it/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-stats-widget/it/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-frontpage/it/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-gamification/it/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-geoip/it/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-github-sponsors/it/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-html-errors/it/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ignore-users/it/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-impersonate/it/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-linguist/it/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-links/it/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-mason/it/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-masquerade/it/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-merge-discussions/it/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-notes/it/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-warnings/it/) |
| [`fof/nightmode`](https://github.com/FriendsOfFlarum/nightmode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-nightmode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-nightmode/it/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-oauth/it/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pages/it/) |
| [`fof/passport`](https://github.com/FriendsOfFlarum/passport) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-passport/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-passport/it/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/it/) |
| [`fof/pretty-mail`](https://github.com/FriendsOfFlarum/pretty-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-pretty-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pretty-mail/it/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-prevent-necrobumping/it/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pwned-passwords/it/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-reactions/it/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-recaptcha/it/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-secure-https/it/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sentry/it/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-share-social/it/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sitemap/it/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-socialprofile/it/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-split/it/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-subscribed/it/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-synopsis/it/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-terms/it/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/it/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/it/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-directory/it/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-username-request/it/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-webhooks/it/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-lscache/it/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/it/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-my-tags/it/) |
| [`akr/chevereto`](https://github.com/AKR-Developers/flarum-chevereto) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/akr-chevereto/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/akr-chevereto/it/) |
| [`annonny/flarum-dice`](https://github.com/mizhiyugan529/flarum-dice) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/annonny-dice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/annonny-dice/it/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/antoinefr-money/it/) |
| [`archlinux-de/flarum-click-image`](https://github.com/archlinux-de/flarum-click-image) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/archlinux-de-click-image/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/archlinux-de-click-image/it/) |
| [`askvortsov/flarum-article-series`](https://github.com/askvortsov1/flarum-article-series) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/askvortsov-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-article-series/it/) |
| [`askvortsov/flarum-auto-moderator`](https://github.com/askvortsov1/flarum-automod) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/askvortsov-auto-moderator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-auto-moderator/it/) |
| [`askvortsov/flarum-help-tags`](https://github.com/askvortsov1/flarum-help-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/askvortsov-help-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-help-tags/it/) |
| [`askvortsov/flarum-markdown-tables`](https://github.com/askvortsov1/flarum-markdown-tables) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/askvortsov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-markdown-tables/it/) |
| [`askvortsov/flarum-pwa`](https://github.com/askvortsov1/flarum-pwa) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/askvortsov-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-pwa/it/) |
| [`askvortsov/flarum-rich-text`](https://github.com/askvortsov1/flarum-rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/askvortsov-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-rich-text/it/) |
| [`askvortsov/flarum-saml`](https://github.com/askvortsov1/flarum-saml) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/askvortsov-saml/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-saml/it/) |
| [`blessing/flarum-oauth-client`](https://github.com/bs-community/flarum-oauth-client) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blessing-oauth-client/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blessing-oauth-client/it/) |
| [`blomstra/conversations`](https://github.com/blomstra/flarum-ext-conversations) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-conversations/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-conversations/it/) |
| [`blomstra/database-queue`](https://github.com/blomstra/flarum-ext-database-queue) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-database-queue/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-database-queue/it/) |
| [`blomstra/flag-duplicates`](https://github.com/blomstra/flarum-ext-flag-duplicate) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-flag-duplicates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-flag-duplicates/it/) |
| [`blomstra/fontawesome`](https://github.com/blomstra/flarum-ext-fontawesome) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-fontawesome/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-fontawesome/it/) |
| [`blomstra/mark-unread`](https://github.com/blomstra/flarum-ext-mark-unread) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-mark-unread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-mark-unread/it/) |
| [`blomstra/oauth-apple`](https://github.com/blomstra/flarum-ext-oauth-apple) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-oauth-apple/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-oauth-apple/it/) |
| [`blomstra/oauth-slack`](https://github.com/blomstra/flarum-ext-oauth-slack) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-oauth-slack/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-oauth-slack/it/) |
| [`blomstra/s3-assets`](https://github.com/blomstra/flarum-ext-s3-assets) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-s3-assets/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-s3-assets/it/) |
| [`blomstra/search`](https://github.com/blomstra/flarum-ext-search) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-search/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-search/it/) |
| [`blomstra/secondary-tags-toggler`](https://github.com/blomstra/flarum-ext-secondary-tags-toggler) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-secondary-tags-toggler/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-secondary-tags-toggler/it/) |
| [`blomstra/sort-order-toggle`](https://github.com/blomstra/flarum-ext-sort-order-toggle) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-sort-order-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-sort-order-toggle/it/) |
| [`blomstra/web3`](https://github.com/blomstra/flarum-ext-web3) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-web3/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-web3/it/) |
| [`blomstra/welcome-login`](https://github.com/blomstra/flarum-ext-welcome-login) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-welcome-login/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-welcome-login/it/) |
| [`blt950/oauth-generic`](https://github.com/blt950/flarum-ext-oauth-generic) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blt950-oauth-generic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blt950-oauth-generic/it/) |
| [`cadiducho/bbcode`](https://github.com/EdorasMinecraft/BBcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/cadiducho-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cadiducho-bbcode/it/) |
| [`cccyun/flarum-clogin-oauth`](https://github.com/netcccyun/flarum-clogin-oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/cccyun-clogin-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cccyun-clogin-oauth/it/) |
| [`clarkwinkelmann/catch-the-fish`](https://github.com/clarkwinkelmann/catch-the-fish) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-catch-the-fish/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-catch-the-fish/it/) |
| [`clarkwinkelmann/flarum-ext-anonymous-posting`](https://github.com/clarkwinkelmann/flarum-ext-anonymous-posting) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-anonymous-posting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-anonymous-posting/it/) |
| [`clarkwinkelmann/flarum-ext-author-change`](https://github.com/clarkwinkelmann/flarum-ext-author-change) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-author-change/it/) |
| [`clarkwinkelmann/flarum-ext-clippy`](https://github.com/clarkwinkelmann/flarum-ext-clippy) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-clippy/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-clippy/it/) |
| [`clarkwinkelmann/flarum-ext-collapsible-posts`](https://github.com/clarkwinkelmann/flarum-ext-collapsible-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-collapsible-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-collapsible-posts/it/) |
| [`clarkwinkelmann/flarum-ext-colorful-borders`](https://github.com/clarkwinkelmann/flarum-ext-colorful-borders) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-colorful-borders/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-colorful-borders/it/) |
| [`clarkwinkelmann/flarum-ext-composer-page`](https://github.com/clarkwinkelmann/flarum-ext-composer-page) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-composer-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-composer-page/it/) |
| [`clarkwinkelmann/flarum-ext-create-user-modal`](https://github.com/clarkwinkelmann/flarum-ext-create-user-modal) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-create-user-modal/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-create-user-modal/it/) |
| [`clarkwinkelmann/flarum-ext-default-image-alt`](https://github.com/clarkwinkelmann/flarum-ext-default-image-alt) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-default-image-alt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-default-image-alt/it/) |
| [`clarkwinkelmann/flarum-ext-discussion-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-discussion-bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-discussion-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-discussion-bookmarks/it/) |
| [`clarkwinkelmann/flarum-ext-email-as-display-name`](https://github.com/clarkwinkelmann/flarum-ext-email-as-display-name) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-email-as-display-name/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-as-display-name/it/) |
| [`clarkwinkelmann/flarum-ext-email-whitelist`](https://github.com/clarkwinkelmann/flarum-ext-email-whitelist) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-email-whitelist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-whitelist/it/) |
| [`clarkwinkelmann/flarum-ext-emojionearea`](https://github.com/clarkwinkelmann/flarum-ext-emojionearea) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-emojionearea/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-emojionearea/it/) |
| [`clarkwinkelmann/flarum-ext-external-email-validation`](https://github.com/clarkwinkelmann/flarum-ext-external-email-validation) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-external-email-validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-external-email-validation/it/) |
| [`clarkwinkelmann/flarum-ext-featured-discussions`](https://github.com/clarkwinkelmann/flarum-ext-featured-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-featured-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-featured-discussions/it/) |
| [`clarkwinkelmann/flarum-ext-first-post-approval`](https://github.com/clarkwinkelmann/flarum-ext-first-post-approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-first-post-approval/it/) |
| [`clarkwinkelmann/flarum-ext-follow-tags-prompt`](https://github.com/clarkwinkelmann/flarum-ext-follow-tags-prompt) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-follow-tags-prompt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-follow-tags-prompt/it/) |
| [`clarkwinkelmann/flarum-ext-formatted-banner`](https://github.com/clarkwinkelmann/flarum-ext-formatted-banner) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-formatted-banner/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-formatted-banner/it/) |
| [`clarkwinkelmann/flarum-ext-group-invitation`](https://github.com/clarkwinkelmann/flarum-ext-group-invitation) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-group-invitation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-invitation/it/) |
| [`clarkwinkelmann/flarum-ext-group-list`](https://github.com/clarkwinkelmann/flarum-ext-group-list) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-group-list/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-list/it/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-likes-received/it/) |
| [`clarkwinkelmann/flarum-ext-mass-actions`](https://github.com/clarkwinkelmann/flarum-ext-mass-actions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-mass-actions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-mass-actions/it/) |
| [`clarkwinkelmann/flarum-ext-passwordless`](https://github.com/clarkwinkelmann/flarum-ext-passwordless) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-passwordless/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-passwordless/it/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-popular-discussion-badge/it/) |
| [`clarkwinkelmann/flarum-ext-post-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-post-bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-post-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-bookmarks/it/) |
| [`clarkwinkelmann/flarum-ext-post-permissions`](https://github.com/clarkwinkelmann/flarum-ext-post-permissions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-post-permissions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-permissions/it/) |
| [`clarkwinkelmann/flarum-ext-predefined-avatars`](https://github.com/clarkwinkelmann/flarum-ext-predefined-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-predefined-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-predefined-avatars/it/) |
| [`clarkwinkelmann/flarum-ext-roll-die`](https://github.com/clarkwinkelmann/flarum-ext-roll-die) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-roll-die/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-roll-die/it/) |
| [`clarkwinkelmann/flarum-ext-scratchpad`](https://github.com/clarkwinkelmann/flarum-ext-scratchpad) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-scratchpad/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-scratchpad/it/) |
| [`clarkwinkelmann/flarum-ext-see-past-first-post`](https://github.com/clarkwinkelmann/flarum-ext-see-past-first-post) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-see-past-first-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-see-past-first-post/it/) |
| [`clarkwinkelmann/flarum-ext-shadow-ban`](https://github.com/clarkwinkelmann/flarum-ext-shadow-ban) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-shadow-ban/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-shadow-ban/it/) |
| [`clarkwinkelmann/flarum-ext-status`](https://github.com/clarkwinkelmann/flarum-ext-status) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-status/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-status/it/) |
| [`clarkwinkelmann/flarum-ext-translation-inspector`](https://github.com/clarkwinkelmann/flarum-ext-translation-inspector) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-translation-inspector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-translation-inspector/it/) |
| [`clarkwinkelmann/flarum-ext-username-blacklist`](https://github.com/clarkwinkelmann/flarum-ext-username-blacklist) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-username-blacklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-username-blacklist/it/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-who-read/it/) |
| [`club-1/flarum-ext-cross-references`](https://github.com/club-1/flarum-ext-cross-references) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/club-1-cross-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/club-1-cross-references/it/) |
| [`datlechin/flarum-add-like-controls`](https://github.com/datlechin/flarum-add-like-controls) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-add-like-controls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-add-like-controls/it/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-birthdays/it/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-copy-links/it/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-discussion-overview/it/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-keyboard-shortcuts/it/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-link-preview/it/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-posted-on/it/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-pronouns/it/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-scroll-buttons/it/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-signup-button/it/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-silent-edit/it/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-tag-passwords/it/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-title-length/it/) |
| [`davwheat/custom-sidenav-links`](https://github.com/davwheat/flarum-ext-custom-sidenav-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/davwheat-custom-sidenav-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-custom-sidenav-links/it/) |
| [`davwheat/flarum-ext-ads`](https://github.com/davwheat/flarum-ext-ads) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/davwheat-ads/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-ads/it/) |
| [`davwheat/flarum-ext-share`](https://github.com/davwheat/flarum-ext-share) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/davwheat-share/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-share/it/) |
| [`dem13n/discussion-cards`](https://github.com/Dem13n/discussion-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/dem13n-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-discussion-cards/it/) |
| [`dem13n/topic-starter-label`](https://github.com/Dem13n/topic-starter-label) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/dem13n-topic-starter-label/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-topic-starter-label/it/) |
| [`ffans/clipboardjs`](https://github.com/FFans/clipboardjs) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ffans-clipboardjs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ffans-clipboardjs/it/) |
| [`flamarkt/taxonomies`](https://github.com/flamarkt/taxonomies) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flamarkt-taxonomies/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-taxonomies/it/) |
| [`flarumite/simple-spoilers`](https://github.com/flarumite/simple-spoilers) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flarumite-simple-spoilers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarumite-simple-spoilers/it/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flectar-turnstile/it/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-author-filter/it/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-password-strength/it/) |
| [`gtdxyz/flarum-ext-badges`](https://github.com/daocatt/flarum-ext-badges) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/gtdxyz-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-badges/it/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-leaderboard/it/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-notificationhub/it/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-follow-users/it/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-gravatar/it/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-html-head/it/) |
| [`ianm/level-ranks`](https://github.com/imorland/level-ranks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ianm-level-ranks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-level-ranks/it/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-amazon/it/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-twitch/it/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-online-guests/it/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/import-ai-webhook-notification/it/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/jslirola-login2seeplus/it/) |
| [`justoverclock/auto-post-count-badge`](https://github.com/justoverclockl/auto-post-count-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-auto-post-count-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-auto-post-count-badge/it/) |
| [`justoverclock/be-active-user-indicator`](https://github.com/justoverclockl/active-user-indicator) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-be-active-user-indicator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-be-active-user-indicator/it/) |
| [`justoverclock/best-answer-badge`](https://github.com/justoverclockl/best-answer-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-best-answer-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-best-answer-badge/it/) |
| [`justoverclock/broken-links-checker`](https://github.com/justoverclockl/broken-links-checker) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-broken-links-checker/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-broken-links-checker/it/) |
| [`justoverclock/check-duplicate-discussions`](https://github.com/justoverclockl/check-duplicate-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-check-duplicate-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-check-duplicate-discussions/it/) |
| [`justoverclock/composer-autocomplete`](https://github.com/justoverclockl/composer-autocomplete) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-composer-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-composer-autocomplete/it/) |
| [`justoverclock/country-flags`](https://github.com/justoverclockl/country-flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-country-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-country-flags/it/) |
| [`justoverclock/custom-header`](https://github.com/justoverclockl/custom-header) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-custom-header/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-header/it/) |
| [`justoverclock/custom-html-widget`](https://github.com/justoverclockl/custom-html-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-custom-html-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-html-widget/it/) |
| [`justoverclock/discussion-info`](https://github.com/justoverclockl/discussions-info) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-discussion-info/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-info/it/) |
| [`justoverclock/edit-posts`](https://github.com/justoverclockl/edit-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-edit-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-edit-posts/it/) |
| [`justoverclock/events-countdown`](https://github.com/justoverclockl/events-countdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-events-countdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-events-countdown/it/) |
| [`justoverclock/feautured-discussions-widget`](https://github.com/justoverclockl/feautured-discussions-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-feautured-discussions-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feautured-discussions-widget/it/) |
| [`justoverclock/first-visit-indexpage`](https://github.com/justoverclockl/first-visit-indexpage) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-first-visit-indexpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-first-visit-indexpage/it/) |
| [`justoverclock/first-visit-popup`](https://github.com/justoverclockl/first-visit-popup) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-first-visit-popup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-first-visit-popup/it/) |
| [`justoverclock/flachat`](https://github.com/justoverclockl/flachat) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-flachat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-flachat/it/) |
| [`justoverclock/flarum-ext-dontgoaway`](https://github.com/justoverclockl/flarum-ext-dontgoaway) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-dontgoaway/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-dontgoaway/it/) |
| [`justoverclock/flarum-ext-feedback`](https://github.com/justoverclockl/flarum-ext-feedback) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-feedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feedback/it/) |
| [`justoverclock/flarum-ext-guestengagement`](https://github.com/justoverclockl/flarum-ext-guestengagement) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-guestengagement/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-guestengagement/it/) |
| [`justoverclock/flarum-ext-hashtag`](https://github.com/justoverclockl/flarum-ext-hashtag) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-hashtag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hashtag/it/) |
| [`justoverclock/flarum-ext-infocards`](https://github.com/justoverclockl/flarum-ext-infocards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-infocards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-infocards/it/) |
| [`justoverclock/flarum-ext-keywords`](https://github.com/justoverclockl/flarum-ext-keywords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-keywords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-keywords/it/) |
| [`justoverclock/flarum-ext-purify`](https://github.com/justoverclockl/flarum-ext-purify) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-purify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-purify/it/) |
| [`justoverclock/flarum-ext-pwgen`](https://github.com/justoverclockl/flarum-ext-pwgen) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-pwgen/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-pwgen/it/) |
| [`justoverclock/flarum-ext-realtimecode`](https://github.com/justoverclockl/flarum-ext-realtimecode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-realtimecode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-realtimecode/it/) |
| [`justoverclock/flarum-ext-socialcards`](https://github.com/justoverclockl/flarum-ext-socialcards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-socialcards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-socialcards/it/) |
| [`justoverclock/flarum-ext-toastme`](https://github.com/justoverclockl/flarum-ext-toastme) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-toastme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-toastme/it/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-welcomebox/it/) |
| [`justoverclock/geo-weather`](https://github.com/justoverclockl/geo-weather) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-geo-weather/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-geo-weather/it/) |
| [`justoverclock/header-slideshow`](https://github.com/justoverclockl/header-slideshow) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-header-slideshow/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-header-slideshow/it/) |
| [`justoverclock/hot-discussions`](https://github.com/justoverclockl/hot-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-hot-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions/it/) |
| [`justoverclock/hot-discussions-cards`](https://github.com/justoverclockl/hot-discussions-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-hot-discussions-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions-cards/it/) |
| [`justoverclock/igdb-api`](https://github.com/justoverclockl/igdb-api) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-igdb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-igdb-api/it/) |
| [`justoverclock/imdb-api`](https://github.com/justoverclockl/imdb-api) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-imdb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-imdb-api/it/) |
| [`justoverclock/last-post-useravatar`](https://github.com/justoverclockl/last-post-useravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-last-post-useravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-post-useravatar/it/) |
| [`justoverclock/last-registered-users`](https://github.com/justoverclockl/last-registered-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-last-registered-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-registered-users/it/) |
| [`justoverclock/last-tweet`](https://github.com/justoverclockl/last-tweet) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-last-tweet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-tweet/it/) |
| [`justoverclock/last-users-posts`](https://github.com/justoverclockl/last-users-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-last-users-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-users-posts/it/) |
| [`justoverclock/og-meta-tag`](https://github.com/justoverclockl/og-meta-tag) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-og-meta-tag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-og-meta-tag/it/) |
| [`justoverclock/popular-tags`](https://github.com/justoverclockl/popular-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-popular-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-popular-tags/it/) |
| [`justoverclock/staff-members-widget`](https://github.com/justoverclockl/staff-member-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-staff-members-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-staff-members-widget/it/) |
| [`justoverclock/theaudiodb-api`](https://github.com/justoverclockl/theaudiodb-api) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-theaudiodb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-theaudiodb-api/it/) |
| [`justoverclock/user-pc-specs`](https://github.com/justoverclockl/user-pc-specs) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-user-pc-specs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-pc-specs/it/) |
| [`justoverclock/user-statistics`](https://github.com/justoverclockl/user-statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-user-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-statistics/it/) |
| [`justoverclock/users-map-location`](https://github.com/justoverclockl/users-map-location) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-users-map-location/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-users-map-location/it/) |
| [`justoverclock/youtube-video-feed`](https://github.com/justoverclockl/youtube-video-feed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-youtube-video-feed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-youtube-video-feed/it/) |
| [`katosdev/signature`](https://github.com/katosdev/signature) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/katosdev-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/katosdev-signature/it/) |
| [`malago/flarum-ads`](https://github.com/malago86/flarum-ads) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/malago-ads/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-ads/it/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-discussion-views/it/) |
| [`miniflar/admin-notepad-widget`](https://github.com/miniflar/admin-notepad-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/miniflar-admin-notepad-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-admin-notepad-widget/it/) |
| [`miniflar/sidenav-download-button`](https://github.com/miniflar/sidenav-download-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/miniflar-sidenav-download-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-sidenav-download-button/it/) |
| [`miniflar/top-like-givers-widget`](https://github.com/miniflar/top-like-givers-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/miniflar-top-like-givers-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-top-like-givers-widget/it/) |
| [`nearata/flarum-ext-cakeday`](https://github.com/Nearata/flarum-ext-cakeday) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/nearata-cakeday/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-cakeday/it/) |
| [`nearata/flarum-ext-dsts`](https://github.com/Nearata/flarum-ext-dsts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/nearata-dsts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-dsts/it/) |
| [`nearata/flarum-ext-embed-twitch`](https://github.com/Nearata/flarum-ext-embed-twitch) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/nearata-embed-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-embed-twitch/it/) |
| [`nearata/flarum-ext-embed-video`](https://github.com/Nearata/flarum-ext-embed-video) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/nearata-embed-video/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-embed-video/it/) |
| [`nearata/flarum-ext-minecraft-avatars`](https://github.com/Nearata/flarum-ext-minecraft-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/nearata-minecraft-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-minecraft-avatars/it/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/it/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-hcaptcha/it/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-github-milestone/it/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-private-facade/it/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-profile-cover/it/) |
| [`therealsujitk/flarum-ext-gifs`](https://github.com/therealsujitk/flarum-ext-gifs) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/therealsujitk-gifs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/therealsujitk-gifs/it/) |
| [`webbinaro/flarum-affiliator`](https://github.com/eddiewebb/flarum-affiliator) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/webbinaro-affiliator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-affiliator/it/) |
| [`webbinaro/flarum-age-check`](https://github.com/eddiewebb/flarum-age-check) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/webbinaro-age-check/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-age-check/it/) |
| [`webbinaro/flarum-calendar`](https://github.com/eddiewebb/flarum-calendar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/webbinaro-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-calendar/it/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`blomstra/payments`](https://flarum.org/extension/blomstra/payments) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-payments/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-payments/it/) |
| [`blomstra/readme`](https://flarum.org/extension/blomstra/readme) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-readme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-readme/it/) |
| [`blomstra/realtime`](https://flarum.org/extension/blomstra/realtime) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/blomstra-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-realtime/it/) |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-backup/it/) |
| [`davwheat/virtual-authors`](https://flarum.org/extension/davwheat/virtual-authors) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/davwheat-virtual-authors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-virtual-authors/it/) |
| [`glowingblue/localizd`](https://flarum.org/extension/glowingblue/localizd) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/glowingblue-localizd/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-localizd/it/) |
| [`ianm/translate`](https://flarum.org/extension/ianm/translate) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/ianm-translate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-translate/it/) |
| [`justoverclock/auto-post-badge-pro`](https://flarum.org/extension/justoverclock/auto-post-badge-pro) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-auto-post-badge-pro/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-auto-post-badge-pro/it/) |
| [`justoverclock/discord-widget`](https://flarum.org/extension/justoverclock/discord-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-discord-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discord-widget/it/) |
| [`justoverclock/discussion-tags`](https://flarum.org/extension/justoverclock/discussion-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-discussion-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-tags/it/) |
| [`justoverclock/export-post-to-pdf`](https://flarum.org/extension/justoverclock/export-post-to-pdf) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-export-post-to-pdf/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-export-post-to-pdf/it/) |
| [`justoverclock/frontend-blog`](https://flarum.org/extension/justoverclock/frontend-blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-frontend-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-frontend-blog/it/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-related-discussions/it/) |
| [`justoverclock/reputation-score`](https://flarum.org/extension/justoverclock/reputation-score) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-reputation-score/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-reputation-score/it/) |
| [`justoverclock/steam-api`](https://flarum.org/extension/justoverclock/steam-api) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-steam-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-steam-api/it/) |
| [`justoverclock/website-live-screenshot`](https://flarum.org/extension/justoverclock/website-live-screenshot) | [![Translation status](https://weblate.rob006.net/widgets/flarum/it/justoverclock-website-live-screenshot/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-website-live-screenshot/it/) |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/it.js).
