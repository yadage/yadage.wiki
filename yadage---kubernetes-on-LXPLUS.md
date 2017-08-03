The are short notes how to run `yadage` on the LXPLUS nodes at CERN. Right now it requires some custom setup via `yadage-contrib` but it works.

```
scl enable rh-python34 zsh
virtualenv venv
source venv/bin/activate
pip install yadage kubernetes
export PYTHONPATH=$PWD/yadage-contrib/mounted_state:$PYTHONPATH
export PYTHONPATH=$PWD/yadage-contrib/kubernetes_backend:$PYTHONPATH
export PACKTIVITY_STATEPROVIDER=mounted_posix
export PACKTIVITY_ASYNCBACKEND_OPTS=backendopt.yml
export PACKTIVITY_ASYNCBACKEND=kubebackend:KubeBackend:KubeProxy
```

```
cat << EOF > backendopt.yml
kubeconfigloc: <path to your kubernetes config file>
EOF
```

```
cat << EOF > mount.yml
cephfs:
  monitors: [list of monitors]
  user: <manila share user>
  secretRef:
    name: <secret name>
  path: <path>
EOF
```

```
yadage-run \
  fromenv:workdir4 \
  -b fromenv madgraph_delphes.yml \
  -t from-github/phenochain \
  -p nevents=100 \
  -d mountspec=mount.yml \
  --metadir wflowmeta \
  --no-visualize
```