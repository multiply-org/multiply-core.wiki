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

In this section we list CLI and API definitions. These are opened here for discussion. They shall ultimately be implemented and used by other components.

## Data Access Component

### Command Line Interface

    multiply get_data_urls --config CONFIG --roi ROI --start_time START_TIME --end_time END_TIME 
        --end_time END_TIME --data_types DATA_TYPES --DOWNLOAD --working_dir WORKING_DIR 
        --download_dir DOWNLOAD_DIR
        Retrieves a list of urls for the data that intersect with the roi, lie between 
        start_time and end_time and are any of the specified data_types.
        - config: A config file in YAML format. This file will expect the parameters 
        also listed below:
        - roi: The spatial extent of the region of interest, given as wkt string. EO products 
        that intersect this zone will be included. If not given, it is assumed that the whole 
        globe is the region of interest.
        - start_time: The earliest time for which EO data is requested. Given in ISO format. 
        Must not be later than end_time.
        - end_time: The latest time for which EO data is requested. Given in ISO format, 
        must not be earlier than start_time. Optional.
        - data_types: List of string values. The types of EO data shall actually be retrieved. 
        If not given, no data will be retrieved.
        - download: Whether the data shall be downloaded immediately when it is not already 
        provided. True by default
        - working_dir: Directory to which the list with the urls shall be downloaded.
        - download_dir: Directory to which data shall be downloaded. Mandatory when download 
        is true. NOTE: This might later be replaced, so users might enter 
        a specific data store here.
        Returns: A yaml file consisting of a list of urls. These urls will either point to 
        local or remote data. The file will also contain additional information about the 
        temporal and spatial extent of the EO data.

### Python Interface

    @classmethod
    def get_data_urls(cls, site: str, start_time: str, end_time: str, data_types: list, 
        download: bool, working_dir: str, download_dir: str) -> list:
        """
        Retrieves a list of urls for the data that intersect with the roi, lie between 
        start_time and end_time and are of any of the specified data_types.
        :param site: The spatial extent of the region of interest, given as wkt string. 
        EO products that intersect this zone will be included. If not given, it is assumed that 
        the whole globe is the region of interest.
        :param start_time: The earliest time for which EO data is requested. Given in ISO format. 
        Must not be later than end_time.
        :param end_time: The latest time for which EO data is requested. Given in ISO format, 
        must not be earlier than start_time. Optional.
        :param data_types: List of string values. The types of EO data that shall actually 
        be retrieved. If not given, no data will be retrieved.
        :param download: If true, data that is not locally available will be downloaded to 
        download_dir. True by default.
        :param working_dir: Directory to which the list with the urls shall be downloaded.
        :param download_dir: Directory to which data shall be downloaded. Mandatory when download 
        is true. NOTE: This might later be replaced, so users might enter a specific data store here. 
        :return: a list of urls to files of the requested data types.
        """