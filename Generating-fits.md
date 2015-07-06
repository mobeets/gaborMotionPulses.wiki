## Input data

By default, functions call `io.loadDataByDate()` to load the input data. Currently this function assumes that all input data is located in four folders, relative to this repo's directory:

```
../nancyNeuronFiles
../nancyStimFiles
../patNeuronFiles
../patStimFiles
```

If the input directories listed above change, you should only need to edit the corresponding variables in `io.loadDataByDate()`.

In function arguments monkey names are usually treated as bools; you'll usually see these referred to as `isNancy`. To load the data for a particular day's session, for example:

`data = io.loadDataByDate(dt, isNancy);`

## Fitting

All fitting begins with `fitAllSTRFs()`. The first argument specifies the output folder, while the second specifies which monkey's data to fit. The last argument looks for substrings like `cells` and `behavior` as well as fitting methods like `ASD`, `Flat`, and `ML`. You can list one or multiple of these to fit things in batch.

### Examples

Fitting cells (MT and LIP) with ASD:

```
fitdir = 'runname';
fitAllSTRFs(fitdir, false, 'cells ASD');
fitAllSTRFs(fitdir, true, 'cells ASD');
```

Fitting behavior with ASD, Flat, and ML:

```
fitdir = 'runname';
fitAllSTRFs(fitdir, false, 'behavior ASD Flat ML');
fitAllSTRFs(fitdir, true, 'behavior ASD Flat ML');
```

### Output

By default, the above code would result in output folders as follows:

```
./data/runname-nancy/figs
./data/runname-nancy/fits
./data/runname-pat/figs
./data/runname-pat/fits
```

Images of the fits are in the `figs` folder, while the actual data is in `fits`.

## Loading fits

If you call `fitAllSTRFs()` using the same `fitdir`, the resulting fits will be added to the struct saved in the corresponding `fits` directory.

Here's an example of loading all the fits saved in a given folder, and then accessing the most recent decision fit for that session.

```
>> dt = '20150324a';
>> outdir = 'data/20150615-nancy/fits';
>> fs = io.loadFitsByDate(dt, outdir);

>> fs = 

       MT_10: [1x1 struct]
       MT_11: [1x1 struct]
       MT_12: [1x1 struct]
       MT_13: [1x1 struct]
       MT_14: [1x1 struct]
       MT_15: [1x1 struct]
        MT_3: [1x1 struct]
        MT_4: [1x1 struct]
        MT_5: [1x1 struct]
        MT_6: [1x1 struct]
        MT_7: [1x1 struct]
        MT_8: [1x1 struct]
    decision: [1x1 struct]

>> fs.decision

ans = 

     ASD: {[1x1 struct]}
      ML: {[1x1 struct]}
    Flat: {[1x1 struct]}

>> fs.decision.ASD{end}

ans = 

              dt: '20150324a'
          dt_fit: '15-Jun-2015 19:15:18'
           label: 'decision-ASD'
           shape: [19 7]
           llstr: 'bern'
        foldinds: [630x1 double]
        isLinReg: 0
         centerX: 0
    fitIntercept: 0
         fitType: 'ASD'
        hyperObj: [1x1 struct]
           hyper: [3.3333 0.3679 1.1814]
               w: [133x1 double]
               b: 0
              mu: [134x1 double]
           mu_cv: {5x1 cell}
          scores: [0.8333 0.8730 0.8651 0.8730 0.8730]
       score_dev: 0.8698
    score_cvMean: 0.8635
     score_cvStd: 0.0172
           score: 0.8635
```