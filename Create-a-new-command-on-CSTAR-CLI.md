1. Create a new Python Package under `src/cstar-cli/cstar/cli` .
```
src
├── cstar-cli
│   ├── cstar
│   │   ├── cli
│   │   │   ├── bpd
│   │   │   ├── rtd
│   │   │   ├── tae
│   │   │   └── mycmd
```

2. Add in `src/cstar-cli/setup.py` your command (short) in packages.

E.g. `packages=['cstar.cli', 'cstar.cli.bpd', 'cstar.cli.rtd', 'cstar.cli.tae', 'cstar.cli.mycmd'],`

3. Copy an existing .py file (e.g. `transactionfilter.py`).

4. Rename the class and methods to be called

5. Create a new `__init__.py` file in the package and import the new class created:

```python
from .newfilename import Myclassname
```

6. Add you argument to be parsed in `parser.py`
```
└── src
    └── cstar-cli-core
        ├── cstar
        │   └── cli
        │       └── core
        │           └── parser.py


```

⚠️ ALLWAYS RUN ./install.sh BEFORE TESTING NEW FEATURES ⚠️
