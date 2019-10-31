The **SmartHTSWorkChain** is designed to perform high-throughput screening studies using AiiDA.
# Design

# Workflow

## When do we run the GCMC simulation: 
To take control of this part, the `should_run_gcmc` function take a user-defined decision-making protocol which is called, `run_gcmc_protocol` and it accepts three following arguments:
* `always`: It is **default** and results in skipping the test.

The other two protocols are implemented to provide the possibility of excluding structures where the ideal selectivity is below a threshold. 
* `loose`: By choosing this protocol, workchain only examines the ideal selectivity of `comp1` toward `comp2` and does not take the other components into account.
* `tight`: Herein, the ideal selectivity of `comp1` toward all other components is being assessed. 
**NOTE**: `ideal_selectivity_threshold` keyword is set to `1.0` as the default can be altered by passing the desired value to the workchain parameter. 
# Inputs

# How-to-run