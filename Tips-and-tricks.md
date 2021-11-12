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

## Plot Graphs in Bulk

Artifact's Overview document describe how to plot 2d-histograms for one package. Here's how to plot in bulk. Assuming you want to go through SVG to make sure the graphs work everywhere.

1. Create the list of packages of interest in a separate file. E.g. `head top-1000-pkgs.txt > top-10-pkgs.txt`.

2. Change `OUTPUT_FORMAT` in `scripts/plot.jl` to `svg`.

3. Enter the artifact sandbox (for reproducibility) as described in steps 2-3 of Overview.pdf, `cd pkgs` and:
   ```
   JULIA_PROJECT=../Stability julia -L ../Stability/scripts/plot.jl -e 'plot_all_pkgs("/artifact/top-10-pkgs.txt")'
   ```
   This should produce SVGs under `<package>/figs` for every package in the list. This of course assumes `package` contains raw data distributed with the artifact.

4. Quit the sandbox, `sudo chown -R myuser .` is necessary.

5. There are several ways to convert SVG to PDF. Don't use ImageMagick's `convert` -- it will rasterize. We suggest `inkscape`, e.g.:
   ```bash
   #!/bin/bash
   find . -name "*.svg" -print0 | while read -d $'\0' f
   do
       inkscape "$f" --export-pdf="${f%.svg}.pdf"
   done
   ```
   Then you can collect all PDFs in one dir as they have package names on them: `mkdir ../figs && find . -name "*.pdf" | xargs -I {} mv {} ../figs/ `.
