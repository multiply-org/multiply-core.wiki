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

Command line interfaces are the only interfaces that the orchestrator will use. 

# Application Programming Interface

For some components it does not make sense to call them (solely) via a CLI.

These components will offer programming interfaces that might be called from other components. It might also be possible that objects of classes from one component are used within another component (I expect this to happen for priors, which will be used within an inference engine).

As components communicate with each other directly, these components must be implemented in the same programming language. This language will be Python, as has been agreed on by the members of the MULTIPLY team.
Components that communicate with each other through programming interfaces are:
- Prior Engine 
- Emulation Framework
- Inference Engine