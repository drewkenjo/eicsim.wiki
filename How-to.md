# How to submit jobs
jsub script:
```
JOBNAME:  eicsim
OS:       general
TRACK:    simulation
MEMORY:   4 GB
PROJECT:  clas12
COMMAND:
unzip stl.zip
./simulateIR input.blund

OTHER_FILES:
/work/clas12/.../eicsim/stl.zip
/work/clas12/.../eicsim/build/simulateIR
OUTPUT_DATA: IR.root
OUTPUT_TEMPLATE: /volatile/clas12/.../eic/v210213.g1/IR_@INPUT_DATA@.root
INPUT_DATA: input.blund
INPUT_FILES:
```

# How to prepare binary input files

* split input file into equal bunches of 7.5M photons: `split -d -a4 -b 180000000 SR-PHOTONS-LUND-NOFMT.OUT`
* take first 750K photons from a file: `head -c 180000000 SR-PHOTONS-LUND-NOFMT.OUT > test.blund`