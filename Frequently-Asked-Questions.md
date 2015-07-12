# Frequently Asked Questions

This page is meant for commonly asked questions that **aren't** answered in the [README](https://github.com/splewis/csgo-multi-1v1/blob/master/README.md).

### How do I change the game cvars set by the plugin?

Edit them in ``cfg/sourcemod/multi1v1/game_cvars.cfg``.

### How can I disable pistols in non-pistol rounds?

Set ``sm_multi1v1_pistol_behavior`` to 0 in ``cfg/sourcemod/multi1v1/multi1v1.cfg``.


### How can I disable pistols in AWP rounds only?

In ``cfg/sourcemod/multi1v1/multi1v1.cfg``, set:
- ``sm_multi1v1_pistol_behavior`` to 3
- ``sm_multi1v1_default_pistol`` to ""