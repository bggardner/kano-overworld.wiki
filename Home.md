# Kano Python Packages
| module | Source | Dependencies |
|---|---|---|
| kano | [kano-toolset](https://github.com/bggardner/kano-toolset) | kano.notifications, kano_i18n |
| kano.notifications | [kano-widgets](http://dev.kano.me/archive-stretch/pool/main/k/kano-widgets/kano-widgets_4.2.1-0.20190123build3_all.deb) | |
| kano_avatar | [kano-profile](http://dev.kano.me/archive-stretch/pool/main/k/kano-profile/kano-profile_4.3.3-0-0.20191004build2_all.deb) | kano_content |
| kano_blocks | [kano-blocks](http://dev.kano.me/archive-stretch/pool/main/k/kano-blocks/kano-blocks_4.3.0-0-0.20190703_all.deb) | kano_profile, kano_settings, kano_webengine, kano_world |
| kano_content | [kano-content](http://dev.kano.me/archive-stretch/pool/main/k/kano-content/kano-content_2.2.0-2.20161020_all.deb)
| kano_i18n | [kano-i18n](https://github.com/bggardner/kano-i18n) | |
| kano_profile | [kano-profile](http://dev.kano.me/archive-stretch/pool/main/k/kano-profile/kano-profile_4.3.3-0-0.20191004build2_all.deb) | kano_avatar, kano_profile_gui |
| kano_profile_gui | [kano-profile](http://dev.kano.me/archive-stretch/pool/main/k/kano-profile/kano-profile_4.3.3-0-0.20191004build2_all.deb) | |
| kano_settings | [kano-settings](http://dev.kano.me/archive-stretch/pool/main/k/kano-settings/kano-settings_4.3.3-0-0.20190916_armhf.deb) | |
| kano_webengine | [kano-webengine](http://dev.kano.me/archive-stretch/pool/main/k/kano-webengine/kano-webengine_4.3.2-0-0.20191010build2_armhf.deb) | kano |
| kano_world | [kano-profile](http://dev.kano.me/archive-stretch/pool/main/k/kano-profile/kano-profile_4.3.3-0-0.20191004build2_all.deb) | |
| linux_story | [terminal-quest](https://github.com/bggardner/terminal-quest) | kano, kano_i18n, kano_profile |
| (make-pong) | [make-pong](https://github.com/bggardner/make-pong) | kano_blocks, kano_profile |

# Notes
Story Mode has many mini-games that use the Kano Dashboard system to switch between them.  Therefore, this file needs to exist:

**/usr/bin/kano-dashboard-queue-command**
```
#!/bin/bash
love_mode="/tmp/dashtest-kanoOverworld"
echo $* >"$love_mode"
```
and this application needs to be running:

**/usr/bin/kano-dashboard-supervisor**
```
#!/bin/bash
love_mode="/tmp/dashtest-kanoOverworld"
rm $love_mode
while true; do
    if [ -f "$love_mode" ]; then
        while [ -f "$love_mode" ]; do
            /bin/sh "$love_mode"
            if [ -f "$love_mode" ]; then
                rm -f $love_mode
                /usr/bin/kano-overworld
            fi
        done
    fi
done
exit 0
```