### Work Session 9/14/22

- Running `jk_tester.py`
   - `nano /usr/local/bin/hsp2`
      - Top line in this file notes the python executable to be used (python 3 in this case): `#!/usr/bin/python3`
      - Note: "#" is not a comment in this context, it is a shebang line
      - Added this header to `jk_tester.py`
   - helpful commands: 
      - `python2 -m site`
      - `python3 -m site`
   - setting binary user permissions 
      - `chmod 755 jk_tester.py`
         - chmod [owner][group][others], 755 equivalent to rw rx rx
      - only have to execute this once, then file permissions are changed forever till you run chmod again
   - How to run 
      - `./jk_tester.py` (assuming `jk_tester.py` has the header `#!/usr/bin/python3`)
      - OR: `python3 jk_tester.py` (header not needed)
- Code Updates
   - Updated `specl()` and `_specl_()` to take input parameter "ui" NOT "uci"
      - ui is the Numba-ized uci
   - Should send `ts_save` and `ts`
      - At the beginning of the simulation `ts` is zero
      - `ts_save` is our state
- Where do the objects come in? 
   - Ans: we don't know yet. One way of doing it is in special actions since that facility is in there. We know special actions can modify state variables, which is exactly what the objects will do 
- General HSP2 notes  
   - The .uci file specifies which .wdm files get pulled in
   - `import_uci` 1) imports the uci & 2) imports all the wdm timeseries data 
   - in the CBP model the demands come in through a wdm, timeseries of demands for every day in the simulation
   - test10 does not do withdrawals
   - Some of our questions: 
      - How does `OUTDGT` operate? -> gets passed to `_hydr_()`, runs `demand()`
      - How does `demand()` operate? -> several calls to `demand()` but presumably it only executes once in the loop (lots of if statements)
   - the **lowecase** variable name is the pass by reference of the **UPPERCASE** variable in the current timestep 
   - The withdrawals are represented as the diversions in the uci. example:
      - DIVR = non-ag
      - DIVA = agricultural 
       ```
       *** DIVERSIONS
       WDM3  3007 DIVR     ENGLZERO          SAME RCHRES   1     EXTNL  OUTDGT 1
       WDM3  3008 DIVA     ENGLZERO          SAME RCHRES   1     EXTNL  OUTDGT 2
       ```
      - This describes the timeseries and where to look in the wdm
      - We expect only 1 of the OUTDGT to have data 
      - The HARP hydr export will contain what we need: https://github.com/HARPgroup/HARParchive/issues/541
   - `demand()`
      - See `od.sum()` -> we're assuming this sums the multiple OUTDGTs in the wdm
         - the uci syas how many are summed, the above example has 2
   - We think `OUTDGT` is the way to do the withdrawals
   - We should probably run hours 
- Running tests
   - New directory created: `/opt/model/HSPsquared/tests/testcbp`
   - Had to do the following within this new directory 
      - `chmod g+w * -R` aka change group to writable recursive (for all files and directories under that directory)
      - `chgrp modelers * -R`
   - Set up test for `PL3_5250_0001`
      - we know this one has pretty big values 
      - uci and wdm files copied over
         - `PL3_5250_0001.uci`
         - `met_A51059.wdm`
         - `prad_A51059.wdm`
         - `ps_sep_div_ams_hsp2_2022_PL3_5250_0001.wdm` (This is where the withdrawals are, the avg is ~51 cfs or mgd?)
         - `PL3_5250_0001.wdm`
      - Modified the date range of the simulation at the top of `PL3_5250_0001.uci` to `START 2001/01/01 END 2001/12/31`