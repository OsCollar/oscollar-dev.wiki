- Remove .bookmarks notecard in LINK_ROOT
- Remove oc_settings script in LINK_ROOT
- Remove oc_root script in LINK_ROOT
- Remove oc_update script in LINK_ROOT
- Remove 'Crawl' anim from animator (but keep '~crawl')
- Add '~jump-top' and '~jump-bottom' anims to animator
- Make sure the Authoriser, Dialog and RLV don't have 'LED' in the desc if they are not LEDs. Do include LED if they are part of the collar design and shouldn't modify themselves. In that case they will never be pieslices.
- Relink optimal:
  - 1 - Root
  - 2 - Authoriser (oc_auth)
  - 3 - Dialog (oc_dialog)
  - 4 - RLV (oc_rlvsys)
  - 5 - Settings (oc_settings etc)
  - 6 - Animator (oc_anim etc)
  - 7 and up is unordered
  - You can verify the core in the Help menu, if linked correctly it should say 'default' else it will say 'handmade'
  - See also [Working on the device](https://github.com/lickx/oscollar-dev/wiki/Working-on-the-device)

- Update web/version
- Push master branch to stable branch
- Tag release (git tag)
- Also create release on github

## Installers
Edit .name in installers accordingly to current version