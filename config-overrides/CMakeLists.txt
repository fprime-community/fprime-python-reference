####
# Project configuration: choices made for the whole build
#
# Os_Console is selected at compile time for the whole build, so the Python console is chosen here and not by the
# deployment.
####
register_fprime_config(
        FprimePythonReferenceConfig
    CHOOSES_IMPLEMENTATIONS
        FprimePython_PythonConsole
    INTERFACE
)
