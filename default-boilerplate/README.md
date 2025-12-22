# Manim animations

## Install `uv` and tinytex with manim LaTeX packages
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

uv python install

curl -sL "https://yihui.org/tinytex/install-bin-unix.sh" | sh

tlmgr install amsmath babel-english cbfonts-fd cm-super count1to ctex doublestroke dvisvgm everysel fontspec frcursive fundus-calligra gnu-freefont jknapltx latex-bin mathastext microtype multitoc physics preview prelim2e ragged2e relsize rsfs setspace standalone tipa wasy wasysym xcolor xetex xkeyval

brew --version

brew install cairo pkg-config
```

## Start manim project
```bash
# install manim in local dir
uv init --python 3.13 manimations
cd manimations
uv add manim

# or install it globally in specific version
uv tool install --python 3.13 manim

# the base path of all tool environments can be determined by running
uv tool dir

# lastly, check
uv run manim checkhealth
```

## Preview animation
```bash
manim -pqh main.py --fps=60 SquareToCircle

manim -s -n 1 main.py --format=png --fps=60 SquareToCircle
```
