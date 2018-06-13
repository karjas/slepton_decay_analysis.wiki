A lot of the configuration files run by CMSSW are generated with a tool called cmsDriver.py. Due to the fragmented nature of the official CMSSW documentation, I will do my best to collect the relevant information here as I have understood it. Everything has been done with CMSSW_9_2_3 unless otherwise specified.

# 0) Some links to the official documentation
[cmsDriver.py -documentation](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideCmsDriver)

[FastSim -overview](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideFastSimulation)

# 1) The configuration generator -macro

An executable configuration file can be created with the following command:
```bash
cmsDriver.py fragment.py -s GEN,SIM -n 100 --conditions auto:mc --filein file:slr.lhe --filetype=LHE --python_filename testi11.py --fast --pileup=NoPileUp --fileout file:slrTesti.root --datatier GEN-SIM --eventcontent RAWSIM
```
The file will create and run configuration file testi11.py which contains GENeration and SIMulation steps for 100 events that use slr.lhe as input. The output will be saved in slrTesti.root -file.

------
#### fragment.py

The first argument, fragment.py, is a python file that is used to load the generator and its options to the configuration file. When reading .lhe file as input, this fragment is mandatory. The contents of the fragment will be described in more detail in another page.

By default the folder the fragment is assumed to be in is `src/Configuration/Generator/python/` folder. It might be possible to have the configuration files in an another loadable location, but the syntax is still uncelar to me.

-------

#### -s 

This argument defines the steps to be implemented in the run. So far, the options GEN, SIM, DIGI and RECO they appear to be working.

What each of these files does in the configuration file, it includes the corresponding initializations and then the corresponding step in the procedure. In the config file, the steps are found close to the end of the file.

|Step | Code | 
|:---: | :---- |
-GEN | `process.generation_step = cms.Path(process.pgen)`
-SIM | `process.simulation_step = cms.Path(process.psim)















