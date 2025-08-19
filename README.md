# Silverfish

automated document page segmentation and field detection

## Supported Formats

At this time, we only support image formats (jpeg, gif, png, ppm, etc). If you are wanting to extract PDFs (as I use this tool for), please convert them to images yourself first. The reason for this limitation is that PDF->Image conversion is highly OS- and machine-specific, with lots of font- and color- and resolution-related microdecisions that are simply outside the scope of what I am trying to showcase.

```bash
# example command
for file in *.pdf; do sips -s format png -z 3960 3060 $file --out images/$file-01.png; done
```

## Local Development

```bash
# host machine requirements
pip3 install \
    ipykernel \
    jupyter \
    virtualenv

# dev environment requirements (tests & notebooks)
virtualenv .venv_silverfish
source .venv_silverfish/bin/activate
(.venv_silverfish) pip3 install -r requirements-dev.txt
(.venv_silverfish) python3 -m ipykernel install --user --name=.venv_silverfish

# to use the notebooks
PYTHONPATH=./src jupyter notebook
```