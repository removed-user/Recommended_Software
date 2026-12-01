### `debfoster`

When you run `sudo debfoster`, it walks through your installed packages one by one and asks `Keep <package>? [Ynpsiu?]`:

* **Yes (`Y`) / Prune (`p`):** Marks the package as wanted (a "keeper") and skips asking about all of its dependencies.
* **No (`n`):** Marks the package for removal, then moves down the tree to ask if you want to keep its orphaned dependencies.
* **Skip (`s`) / Info (`i`) / Undo (`u`):** Lets you skip for now, inspect the package description, or undo your previous choice.

Once you finish answering, it uninstalls everything you didn't choose to keep (and any dependencies no longer needed by your keepers).

#### A Quick Caveat on `apt-mark`
While `debfoster` predates `apt-mark` and historically maintained its own list in `/var/lib/debfoster/keepers`, modern Debian/Ubuntu users often replicate or sync this workflow with `apt-mark` using:

* **`apt-mark minimize-manual`:** Automatically marks dependencies of metapackages as `auto` so `apt autoremove` can clean them up.
* **`deborphan`:** A similar older utility that lists orphaned libraries so you can pipe them into `apt purge` or `apt-mark auto`.
