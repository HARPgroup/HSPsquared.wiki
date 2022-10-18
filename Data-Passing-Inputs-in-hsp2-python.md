See Model Inputs work  #30
### Contents
- Identify uci and data table variables used in main.py and pass to domain specific functions (see **Data Passing in main.py**)
- Document `numpy/numba` code library data array passing methods -- see **Passing data in `numpy/numba`**
- Parse and store special action definition in h5 data structure see #24
- Can we set values in the `TIMESERIES/`, such as `TIMESERIES/OBJECTS/ELEMENTS/[element id or pid]`? YES.  See many variants below in operating on `ts` dictionary

### Passing data in `numpy/numba`
Cross-object/process data access
- `ts` is a `numpy` dictionary 
- a `list` can be created from a `ts` via pass-by-reference (views)
  - Modifications to values in the list will propagate back to the original `ts` array
- hsp2 uses numpy arrays for data, and numpy arrays can be passed as "no-copy views", that is, references (see details in #20 ).  Even taking a slice of an array, but NOT taking a single value from the array, i.e.:
  - `x1 = np.array([1,2,3])`
  - `x2=x1[2]`
  - `x2 = x2 * 5`
  - `>>> x2 = 10`
  - `>>> x1 = [1,2,3]` (no change to x1)
  - BUT:
  - `x2=x1[2:]`
  - `x2[0] = x2[0] * 5`
  - `>>> x1 = array([ 1,  2, 15])`

### Data Passing in main.py
Model execution in hsp2 is accomplished by looping through the different major functional sections in UCI, passing the UCI block name, and the internal Python code function (a variable named _function_) to execute that block:
```
 * for activity, function in activities[operation].items():
```
- if statements populate the UI, and TS variables with slimmed down copies of variables that should be accessible
- questions:
  - since ui and ts are local, ie have a narrow domain (for example only the current reach data is passed in ui/ts even in a multi-reach model), does this mean there is no existing means to access cross-domain data passed to block functions?
  - [x] What is the global `hdf5` table/dictionary called? not instantiated, but available via the 
  - could io_manager be a public table, or be used to gain cross-domain access? YES
    - This is the global `hdf5` table/dictionary called? not instantiated, but available top level function (not the `numba` processing routines however)
  - Early in code io_manager appears to be used to grab ui/ts info (find code and verify). maybe this has access to everything and ui and ts are just subsetted for convenience? 
  - what is the use case for cross-domain data access?  
    - water facilities with multiple reaches
  - does data transfer between reaches in a single uci? Ie can rchres001 read data from reachres002?

```
if operation not in ['COPY','GENER']:
                    if (activity == 'HYDR'):
                        errors, errmessages = function(io_manager, siminfo, ui, ts, ftables)
                    elif (activity != 'RQUAL'):
                        errors, errmessages = function(io_manager, siminfo, ui, ts)
                    else:                    
                        errors, errmessages = function(io_manager, siminfo, ui, ui_oxrx, ui_nutrx, ui_plank, ui_phcarb, ts, monthdata)
```

### Numba: "Numba makes Python code fast"
- Understanding numba and the @njit decorator 
   - Excerpt from RESPEC HSPsquared documentation _"The reason for the two functions levels is that Numba does not compile all Python language constructs, any Pandas functions, and some Numpy library functions. So the top level function, `snow()` for example, can be arbitrary Python, Pandas and Numpy code which prepares data to be used by the second level code like `_snow_( )`. The second level code and all routines called by it must be compatible with Numba so that the code can be compiled. Any violation of Numba constraints will prohibit the compilation and force the code to run a Python speed."_
      - https://github.com/respec/HSPsquared/wiki/HSP2_Design_Details#basic-information