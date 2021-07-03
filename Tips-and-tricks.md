## Package list

We use [JuliaPkgsList.jl](https://github.com/julbinb/JuliaPkgsList.jl) to get the list of most popular Julia packages to process. Check out the repo, `cd` into it and try:

```bash
git clone https://github.com/julbinb/JuliaPkgsList.jl.git
cd JuliaPkgsList.jl
./gen-pkgs-list.jl 1000 -o top-1000-ver.txt --nopkgnum -n --includeversion
```

Explanation:

* `-n` for names, not URLs of packages;
* `--nopkgnum` for not adding the number of packages to the file name (I like to give names myself);
* `--includeversion` to get the package versions in the same file. May be useful for reproducibility.