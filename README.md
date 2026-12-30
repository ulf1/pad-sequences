[![PyPI version](https://badge.fury.io/py/pad-sequences.svg)](https://badge.fury.io/py/pad-sequences)
[![PyPi downloads](https://img.shields.io/pypi/dm/pad-sequences)](https://img.shields.io/pypi/dm/pad-sequences)
[![pad-sequences](https://snyk.io/advisor/python/pad-sequences/badge.svg)](https://snyk.io/advisor/python/pad-sequences)
[![Total alerts](https://img.shields.io/lgtm/alerts/g/ulf1/pad-sequences.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/ulf1/pad-sequences/alerts/)
[![Language grade: Python](https://img.shields.io/lgtm/grade/python/g/ulf1/pad-sequences.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/ulf1/pad-sequences/context:python)

# pad-sequences
Pad variable length sequences with multiples features.

## Installation via pip
The `pad-sequences` [git repo](http://github.com/ulf1/pad-sequences) 
is available as [PyPi package](https://pypi.org/project/pad-sequences)

```sh
pip install "pad-sequences>=0.6.0"
```


## Usage

```py
from pad_sequences import pad_sequences_multi
import tensorflow as tf
# import torch

seq = []
seq.append([[1, 1, 1], [2, 2, 2]])
seq.append([[1, 1, 1], [2, 2, 2], [3, 3, 3], [4, 4, 4]])

n_samples = len(seq)
n_features = len(seq[0][0])
n_timesteps = 3

# for input sequences
padded = pad_sequences_multi(seq, padding='pre', value=0, 
                             truncating='pre', maxlen=n_timesteps)
# for output sequences
# padded = pad_sequences_multi(seq, padding='post', value=0, 
#                              truncating='post', maxlen=n_timesteps)

X = tf.reshape(padded, [n_samples, n_timesteps, n_features])
# X = torch.reshape(torch.tensor(padded), [n_samples, n_timesteps, n_features])
```


### Use a different fill value for each feature

Each timestep below contains a temperature and a count. A fill vector
preserves that layout. With post-padding, the extra step goes at the end.

```python
from pad_sequences import pad_sequences_multi

samples = [[[18, 2]], [[20, 1], [21, 3]]]
padded = pad_sequences_multi(samples, maxlen=2, padding="post", value=[-99, 0])
assert padded == [[[18, 2], [-99, 0]], [[20, 1], [21, 3]]]
```

### Truncate a graph and its node features together

For a graph with four nodes, keeping the first three nodes means dropping
every edge touching node 3. Use the same `maxlen` and truncation direction
for the feature rows and the adjacency list.

```python
from pad_sequences import pad_sequences_adjacency, pad_sequences_multi

nodes = [[[1], [2], [3], [4]]]
edges = [[(0, 1), (1, 3), (3, 2), (2, 0)]]
features = pad_sequences_multi(nodes, maxlen=3, truncating="post")
links = pad_sequences_adjacency(edges, seqlen=[4], maxlen=3, truncating="post")
assert features == [[[1], [2], [3]]]
assert links == [[(0, 1), (2, 0)]]
```

Check the [examples](examples/) folder for notebooks.


## Appendix

### Install a virtual environment

```sh
python3 -m venv .venv
source .venv/bin/activate
pip3 install --upgrade pip
pip3 install -r requirements-dev.txt
pip3 install -r requirements-demo.txt
```

(If your git repo is stored in a folder with whitespaces, then don't use the subfolder `.venv`. Use an absolute path without whitespaces.)

### Other python commands

* Jupyter for the examples: `jupyter lab`
* Check syntax: `flake8 --ignore=F401 --exclude=$(grep -v '^#' .gitignore | xargs | sed -e 's/ /,/g')`
* Run Unit Tests: `pytest`

Publish

```sh
pandoc README.md --from markdown --to rst -s -o README.rst
python setup.py sdist 
twine upload -r pypi dist/*
```

### Clean up 

```sh
find . -type f -name "*.pyc" | xargs rm
find . -type d -name "__pycache__" | xargs rm -r
rm -r .pytest_cache
rm -r .venv
```


### Debugging
* Notebooks to profile python code are in the [profile](http://github.com/ulf1/pad-sequences/profile) folder
