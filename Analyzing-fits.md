## Loading ASD fits for analysis

As explained [here](https://github.com/mobeets/gaborMotionPulses/wiki/Generating-fits#loading-fits), you can load fits manually as follows:

```
>> dt = '20150324a';
>> outdir = 'data/20150615-nancy/fits';
>> fs = io.loadFitsByDate(dt, outdir);
```

However, for loading all data at once you should call `tools.makeFitSummaries()`.

This will take a while to run, but then you'll have everything loaded in once place:

```
fitdir = 'sametargs';
vn = tools.makeFitSummaries(['data/' fitdir '-nancy/fits'], true, 'ASD');
vp = tools.makeFitSummaries(['data/' fitdir '-pat/fits'], false, 'ASD');
vs = [vp vn];
```

The above code will load all ASD fits for Pat and Nancy, as well as summary info, into one giant struct array called `vs`:

* CP
* separability and rank
* significance of improvement over ML/Flat weights
* etc.

### Example usage:

* Fits for a particular cell: `vs(strcmp({vs.name}, '20121104-LIP-1'))`
* All MT fits: `vs(strcmp({vs.type}, 'MT'))`
* All LIP fits: `vs(strcmp({vs.type}, 'LIP'))`
* All decision fits: `vs(strcmp({vs.type}, 'decision'))`
* All non-decision fits: `vs(~[vs.isCell])`
* Scores for all MT fits: `[vs(strcmp({vs.type}, 'MT')).score]`
* Names of all LIP cells: `{vs(strcmp({vs.type}, 'LIP')).name}`
* All session dates: `unique({vs.date})`

## Plotting kernels

Once you have the `vs` variable from above, here's a few ways of plotting the kernel for a given cell and decision:

```
>> v0 = vs(strcmp({vs.name}, '20121104-LIP_1'));
>> plot.plotKernel2(v0.wf, v0.Xxy);
```

Alternatively, if you don't have `vs` loaded you can run:

```
>> fitdirbase = '20150615';
>> outdir = 'tmp'; % saves the plot to ./tmp
>> plot.plotKernelByName('20121104-LIP-1', fitdirbase, outdir);
>> plot.plotKernelByName('20121104-decision', fitdirbase, outdir);
```

Finally, you can plot the RF on top of the other RF map (delayed saccades for LIP, hyperflow for MT) as follows:

```
dt = '20150331';
fitdir = 'data/20150615-nancy/fits';
isNancy = true;
cellinds = [4 5];
nSubplots = 2; % if 2, shows PSTH as well
plotAllSaccadeKernelOverlays(dt, fitdir, isNancy, 'ASD', cellinds, nSubplots)
```

## Example data output by tools.makeFitSummaries

```
>> vn(2)

                             dt: '20150304a'
                         dt_fit: '15-Jun-2015 19:52:59'
                          label: 'LIP-1-ASD'
                          shape: [19 7]
                          llstr: 'gauss'
                       foldinds: [212x1 double]
                       isLinReg: 1
                        centerX: 0
                   fitIntercept: 1
                        fitType: 'ASD'
                       hyperObj: [1x1 struct]
                          hyper: [3.2360 320.1433 403.4288 1.9311]
                              w: [133x1 double]
                              b: 57.6934
                             mu: [134x1 double]
                          mu_cv: {5x1 cell}
                         scores: [0.0356 0.0995 0.1725 0.0491 0.1462]
                      score_dev: 0.1239
                   score_cvMean: 0.1006
                    score_cvStd: 0.0594
                          score: 0.1006
                            Xxy: [19x2 double]
                        dirprob: [234x1 double]
                    dirstrength: [234x1 double]
                           name: '20150304a-LIP_1'
                        isNancy: 1
                           type: 'LIP'
                        cellind: 1
                         isCell: 1
                         dPrime: 0.6188
                      hyper_ssq: 320.1433
                       hyper_ro: 3.2360
              hyper_delta_space: 403.4288
               hyper_delta_time: 1.9311
                     score_mean: 0.1006
                              Y: [234x1 double]
                           Yfrz: [11x1 double]
                       targPref: 2
                              C: [234x1 logical]
                           Cfrz: [11x1 logical]
                        ntrials: 212
                           fano: 6.3183
                             wf: [19x7 double]
                          muPos: [134x1 double]
                          muNeg: [134x1 double]
                     muPos_norm: 15.4389
                     muNeg_norm: 0.5794
                           wrat: 0.0362
                          wfDec: [19x7 double]
                     wfDec_corr: -0.0384
                             Yh: [234x1 double]
                            Yh0: [234x1 double]
                           Yres: [234x1 double]
                           Yzer: [10x1 double]
                           Ypos: [234x1 double]
                           Yneg: [234x1 double]
                           cp_Y: 0.7865
                        cp_Yzer: 0.4286
                        cp_Yres: 0.7019
                        cp_Yfrz: 0.5833
                 separabilities: [7x1 double]
             separability_index: 1.0000
           inseparability_index: 1.6084e-11
                       svd_rank: 1
                        wfSvd_U: [19x7 double]
                        wfSvd_V: [7x7 double]
                        wfSvd_S: [7x1 double]
                        wfSvd_1: [19x7 double]
                        wfSvd_2: [19x7 double]
                        wfSvd_3: [19x7 double]
                        muSvd_1: [134x1 double]
                        muSvd_2: [134x1 double]
                        muSvd_3: [134x1 double]
                         YhSvd1: [234x1 double]
                         YhSvd2: [234x1 double]
                         YhSvd3: [234x1 double]
                        Yh0Svd1: [234x1 double]
                        Yh0Svd2: [234x1 double]
                        Yh0Svd3: [234x1 double]
                         svd_ms: [1x11 double]
                        svd_lbs: [1x11 double]
                        svd_ubs: [1x11 double]
                        svd_scs: [6.9244e+03 7.7492e+03 6.8787e+03 6.8787e+03 6.8787e+03 2.4006e+04]
         is_better_than_flat_A1: 0
         is_better_than_flat_A3: 0
         is_better_than_flat_Af: 0
         is_better_than_null_A1: 1
         is_better_than_null_A3: 1
         is_better_than_null_Af: 1
         is_better_than_flat_ML: 0
         is_better_than_null_ML: 0
              is_inseparable_Af: 0
              is_inseparable_A3: 0
           is_better_than_ML_Af: 1
    is_better_than_flat_A1_mean: 1
    is_better_than_flat_A3_mean: 1
    is_better_than_flat_Af_mean: 1
    is_better_than_null_A1_mean: 1
    is_better_than_null_A3_mean: 1
    is_better_than_null_Af_mean: 1
    is_better_than_flat_ML_mean: 0
    is_better_than_null_ML_mean: 0
         is_inseparable_Af_mean: 0
         is_inseparable_A3_mean: 0
      is_better_than_ML_Af_mean: 1

```
