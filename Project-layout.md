
Here is a possible layout for the project (numbers in parentheses refer to the project outline):

```
./
├── code/
│   ├── scrape/                     (1.i)
│   │   ├── OregonFlora.py
│   │   ├── CalFlora.py
│   │   └── CPNWH.py
│   ├── scrub/                      (1.ii)
│   │   ├── OregonFlora.py
│   │   ├── CalFlora.py
│   │   └── CPNWH.py
│   ├── common/
│   │   └── web_interface.py
│   ├── analyze/                    (2)
│   │   ├── count/                     (iii)
│   │   ├── select/                    (v)
│   │   └── score/                     (iv)
│   └── nomenclature/                  (i, ii)
│       ├── build_surjections/
│       └── perform_surjections/
├── docs/
└── tests/
```
