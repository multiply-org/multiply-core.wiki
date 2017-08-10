The config file is a file in YAML format ( https://en.wikipedia.org/wiki/YAML ) that lists parameters that are required during processing by a component. An (early) example of the config file looks like this:

    General:
        - roi : POLYGON ( (0, 0), (0,1 )) # blahblah
        - start_time: 2017-01-01
        - end_time: 2017-12-31
        - time_interval: 1 # 1 day
        - spatial_resolution : 10 # metres
        - state_mask: /path/to/my/state_mask.tif # Or shape?
        - output_directory_root: /some/where/
        # - output_prefix: my_test_33

    Inference:	# inference config
        - parameters:
            - LAI
            - soil_moisture
        - optical_operator_library: some_operator.nc   # Optional
        - sar_operator_library: some_other_operator.nc # Optional
        - a: identity
        - inflation: 1e3`

The parameters in the section 'General' are required by more than one component. They shall ensure that parameter values are equal across all components.
Below the 'General' section there can be component-specific sections which can hold component-specific parameters.