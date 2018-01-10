Here is an example wrapper function for using the results of `dsCalcFR` to plot firing rate in GV:

```matlab
function outdata = gvfr(data, varargin)
  outdata = dsCalcFR(data,'bin_size',1, 'bin_shift',1);
  outdata = {outdata.soma_V_FR(1)};
end
```

Save this in the matlab path, then add `gvfr` to the `dsSimulate` call:
```matlab
dsSimulate(model, 'analysis_functions',{@gvfr});
```