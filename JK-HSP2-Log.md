### Work Session 9/7/22:

- `def _hydr_(ui, ts, COLIND, OUTDGT, rowsFT, funct, Olabels, OVOLlabels, specactions):`
- `def specl(uci, ts, step, specactions):`
- `def _specl_(uci, ts, step, specactions):`

### Week of 9/12/22:
#### HSP2 flowchart (incomplete)
![HSP2_flowchart_2](https://user-images.githubusercontent.com/29379385/190010120-f03febb7-8f6f-45e0-8198-7622abbbeef9.png)


#### Questions:
- I'm having trouble loading any modules on deq1 (deq3)
   - pandas, h5py etc. 
   - spent time adjusting where python looks for the python/module installation
  - hsp2 was having no trouble loading them the last time I ran the model. Check the installation issue: #9
- Where do the different model objects come in to the sequence? https://github.com/HARPgroup/HSPsquared/issues/7
  - We don't know yet. Objects *may* be an enhancement to the `specl` facility from the original model, but it may be more appropriate to make them a separate module but we are using this issue to scope that out.
- When does the demand() function come into play? (located in HYDR.py)
  - `demand()` appears to get arguments pertaining to OUTDGT, hence, I _think_ that anything that alters `OUTDGT` will influence the processing of `demand()`, but a primary purpose of this scoping is to determine precisely how that works.
- Is OUTDGT different from the withdrawal parameter that will be in the `specactions` dictionary?
  - OUTDGT will be *set* by specl entities.
- Where will the parser come into the sequence? 
  - The parser is at the very beginning when we run `hsp2 import_uci`. Check the parser issue for detail. https://github.com/respec/HSPsquared/issues/99
  - it may be a good idea to merge the parser branch into your development branch. It doesn't work, but it dorsn't break anything and it does tie the different functions together.
- Is the HARP hydr CSV the input to `specactions = {}`? https://github.com/HARPgroup/HARParchive/issues/536#issuecomment-1245729144
  - `specactions` is populated when the UCI is read. See https://github.com/respec/HSPsquared/issues/99
- Would be good to have an easy way to visualize model results of test runs (using one of the HARP scripts): https://github.com/HARPgroup/HARParchive/issues/505
  - I project they will have the whole set of hydrology metrics integrated next week. :)


### Work Session 9/14/22:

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
   - Set up test for `PL3_5250_0001` (Occoquan Main Dam watershed)
      - we know this one has pretty big values 
      - uci and wdm files copied over
         - `PL3_5250_0001.uci`
         - `met_A51059.wdm`
         - `prad_A51059.wdm`
         - `ps_sep_div_ams_hsp2_2022_PL3_5250_0001.wdm` (This is where the withdrawals are, the avg is ~51 cfs or mgd?)
         - `PL3_5250_0001.wdm`
      - Modified the date range of the simulation at the top of `PL3_5250_0001.uci` to `START 2001/01/01 END 2001/12/31`

### Work Session 9/21/22

- Do a comparison where we manipulate the withdrawal by a lot, and one where we manipulate it zero
   - Then see what the data looks like in the .h5 file to see if this approach works
   - Set up the `outdgt` (the variables that represent withdrawals)
      - Because really we want to tell it what the withdrawal is and then have it do the management of the withdrawal
- `outdgt` is an array - it supports 3 potential values
- We think:
   - `OUTDGT 1` is `DIVR`
   - `OUTDGT 2` is `DIVA`
- We’ll pass the equations and lookups into `_specl_()`
   - Within `_specl_()` the objects will do their thing and then it’ll log the value to `outdgt`
   - We don’t know where the objects will ultimately come into play BUT for our draft testing purposes, objects will be instantiated within `specl`
   - The objects will say “What value am I setting and how am I setting it”
- In the old model it uses a broadcast to handle the withdrawal
   - We’ll alter that so the river object reads the withdrawal value for all the things contained within it and then sums them
 - River Withdrawal Model
    - This is the idea (but probably a little premature without understanding how the mechanics of the model work): https://github.com/HARPgroup/HSPsquared/issues/27
    - I’ll keep investigating this, How things get modified etc.
- Method
   - We will blank the `outdgt` and then set it ourselves
   - We will zero it even though we don’t really need to, because we’ll be setting it in the `specl` process anyway
   - Right now it’s just helpful to run with some `outdgt` in there for testing