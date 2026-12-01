### `debfoster`

When you run `sudo debfoster`, it walks through your installed packages one by one and asks `Keep <package>? [Ynpsiu?]`:

* **Yes (`Y`) / Prune (`p`):** Marks the package as wanted (a "keeper") and skips asking about all of its dependencies.
* **No (`n`):** Marks the package for removal, then moves down the tree to ask if you want to keep its orphaned dependencies.
* **Skip (`s`)** Skip
* **Info (`i`):** Inspect package description
* **Undo (`u`)** 

Once you finish answering, it uninstalls everything you didn't choose to keep (and any dependencies no longer needed by your keepers).

#### A Quick Caveat on `apt-mark`
While `debfoster` predates `apt-mark` and historically maintained its own list in `/var/lib/debfoster/keepers`, modern Debian/Ubuntu users often replicate or sync this workflow with `apt-mark` using:

* **`apt-mark minimize-manual`:** Automatically marks dependencies of metapackages as `auto` so `apt autoremove` can clean them up.
* **`deborphan`:** A similar older utility that lists orphaned libraries so you can pipe them into `apt purge` or `apt-mark auto`.



#### Comparison to `apt-mark`
Unlike `apt-mark`, which tracks state in APT's native `/var/lib/apt/extended_states`, `debfoster` maintains its own list in `/var/lib/debfoster/keepers`.

You can replicate or sync its workflow *somewhat* with `apt-mark`

But apt mark only sets install reason and apt states, while not selectively calling apt-get based on your selections...
- apt and 
- apt-get
Have very similar, slightly different behaviour, so this tool ends up being much more helpful than simple apt-marks 

* **`deborphan`:** A companion utility that lists orphaned libraries so you can pipe them into `apt purge` or `apt-mark auto`.
