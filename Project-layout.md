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

However, I'm starting to think that there should be a separation of *tools* like the scraper scripts, and the *modules* they will import.

With this in mind, what about organizing it this way?


```
./
├── core/                 *shared code goes here*
│   ├── web_interface.py
│   └── *... other shared code here*
├── tools/                *this is where scripts go*
│   ├── scrape.py                    (1.i)
│   ├── scrub.py                     (1.ii)
│   ├── analyze.py                   (2.iii-v)
│   ├── nomenclature.py              (2.i-ii)
│   └── phylogeny.py
├── docs/
└── tests/
```

Another way I could do it is have the scripts go in a folder and the imported stuff should be in subfolders thereof:

```
./
├── plant_study/
│   ├── scrape/                    (1.i)
│   │   ├── *... scripts go here *
│   │   └── web_interface.py  * example of shared module *
│   ├── scrub/                     (1.ii)
│   │   └── *... scripts and shared modules go here *
│   ├── analyze/                   (2.iii-v)
│   │   └── *... scripts and shared modules go here *
│   ├── nomenclature/              (2.i-ii)
│   │   └── *... scripts and shared modules go here *
│   ├── phylogeny/
│   ├── default.cfg      * This could hold info like where to send data files *
│   └── common.py        * Code common to all the scripts *
├── docs/
└── tests/
```

In this layout, you would run the scripts from the folders they are in (instead of installing them as some sort of python package).