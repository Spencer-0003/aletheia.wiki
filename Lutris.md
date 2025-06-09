Aletheia can automatically backup and restore Lutris game saves using the pre/post script system.

### Enable globally
1. Open preferences.
2. Go to global options.
3. Set the pre-launch script to `aletheia restore --infer lutris` and post-exit script to `aletheia backup --infer lutris`.

### Enable per game
1. Open game configuration.
2. Go to system options.
3. Set the pre-launch script to `aletheia restore --infer lutris` and post-exit script to `aletheia backup --infer lutris`.

![Lutris scripts example](images/lutris_scripts.png)
