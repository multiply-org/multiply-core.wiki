Within the MULTIPLY platform, there are several types of interfaces. Here, we will focus on two types of interfaces: Command Line Interfaces (CLIs) and application programming interfaces (API).
First, Command Line Interfaces and APIs will be explained.

# Command Line Interfaces

Command Line Interfaces (CLIs) shall be provided by all those components that execute processes. When called, the components will exceute the specific process.
The components which shall be called from a command line are (for now):
- Data Access Component
- Coarse Res Pre-processing
- High Res Pre-processing
- SAR Pre-processing
- Emulation framework (when creating an emulator)
- Inference Engine

The result of command line calls are files that are written to a hard drive. Allowed file formats are NetCDF for EO Data, YAML for configuration data, or the native format of EO Data retrieved from the Data Access Component. Components that are called from a CLI operate independently from other components, as they are completely separated from other parts of the platform. In its most radical form this would mean that these components can be implemented in the language of choice of the developers without considering other modules.

Command line interfaces are the only interfaces that the orchestrator will use. An example of how to create a command line interface from python is given at https://github.com/multiply-org/multiply-core/tree/master/cli_example .

# Application Programming Interfaces

For some components it does not make sense to call them (solely) via a CLI.

These components will offer programming interfaces that might be called from other components. It might also be possible that objects of classes from one component are used within another component (I expect this to happen for priors, which will be used within an inference engine).

As components communicate with each other directly, these components must be implemented in the same programming language. This language will be Python, as has been agreed on by the members of the MULTIPLY team.
Components that communicate with each other through programming interfaces are:
- Prior Engine 
- Emulation Framework
- Inference Engine

# Component Interfaces

## Data Access Component

### Command Line Interface

   multiply get_data_urls --config CONFIG --data_types DATA_TYPES --DOWNLOAD download=true
   - config: A config file in YAML format. This file will expect the parameters also listed below:
   - roi: every component shall expect config files setting all parameters, but also offer command line input parameters. When a parameter is declared both in the config file and as an additional CLI parameter, the CLI value will be used.
   - start_time: The earliest time for which EO data is requested. Given in ISO format. Must not be later than end_time.
   - end_time: The latest time for which EO data is requested. Given in ISO format, must not be earlier than start_time. Optional.
   - data_types: List of string values. The types of EO data shall actually be retrieved. If not given, no data will be retrieved.
   - download: Whether the data shall be downloaded immediately when it is not already provided .
   - working_dir: Directory to which the list with the urls shall be downloaded.
   - download_dir: Directory to which data shall be downloaded. NOTE: This might later be replaced, so users might enter a specific data store here.
   Returns: A yaml file consisting of a list of urls. These urls will either point to local or remote data. The file will also contain additional information about the temporal and spatial extent of the EO data.
