# artalk for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for artalk 2.10.1-1,
packaged unmodified from the official upstream Docker image.
Official site: https://artalk.js.org
Help / documentation: https://github.com/ArtalkJS/Artalk
Source repository: https://github.com/fe2131-art/tos-artalk
Publisher: fe2131-art

## Package contents

The submitted package (`artalk-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `artalk-fe2131art.lang`, `artalk-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-artalk#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-artalk (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: by default the server sends nothing out and there is no analytics or telemetry; the comment widget in visitors' browsers loads avatar images from www.gravatar.com and emoticons from cdn.jsdelivr.net unless you change those frontend settings in data/artalk.yml, and email, Akismet, Tencent Cloud or Aliyun moderation, captcha providers (Turnstile, reCAPTCHA, hCaptcha, Geetest), social login and admin notifications (Telegram, Bark, Lark, webhook, DingTalk, Slack, LINE, SMTP) only connect if you configure them. No fixed default credentials: upstream creates no administrator, so a random administrator password and app key are generated on first start into data/initial-credentials.txt in the app data folder and the administrator account admin (admin@example.com) is created with it. Plain HTTP, trusted LAN only as packaged; for a public website put it behind an HTTPS reverse proxy.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: by default the server sends nothing out and there is no analytics or telemetry; the comment widget in visitors' browsers loads avatar images from www.gravatar.com and emoticons from cdn.jsdelivr.net unless you change those frontend settings in data/artalk.yml, and email, Akismet, Tencent Cloud or Aliyun moderation, captcha providers (Turnstile, reCAPTCHA, hCaptcha, Geetest), social login and admin notifications (Telegram, Bark, Lark, webhook, DingTalk, Slack, LINE, SMTP) only connect if you configure them. No fixed default credentials: upstream creates no administrator, so a random administrator password and app key are generated on first start into data/initial-credentials.txt in the app data folder and the administrator account admin (admin@example.com) is created with it. Plain HTTP, trusted LAN only as packaged; for a public website put it behind an HTTPS reverse proxy.
