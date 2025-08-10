Welcome to the access-experiment-generator wiki!

# Overview

The ACCESS Experiment Generator is a tool designed to streamline the creation of one or more experiment configurations from a base “control” experiment setup. Its primary goal is to reduce manual editing and ensure consistent, repeatable workflows, especially when creating large ensembles of experiments. By automating the generation of multiple experiment variants (e.g. parameter perturbations), the Experiment Generator helps researchers efficiently explore sensitivity studies and runs.

# Key features

## 1. Parameter perturbation via YAML input

Users define a suite of parameter changes in a YAML configuration file (the “experiment plan”). Each set of changes corresponds to a new experiment variant. The generator applies these changes to the control experiment configuration files automatically. This allows multiple experiments to be generated in one go without manually editing each configuration. For example, you might specify different values for certain namelist parameters or configuration options in the YAML for each experiment case, and the generator will produce those modified configs.

## 2. Branch-based version control workflow

The generator leverages Git branching to manage the new experiments. Starting from a control experiment (on a given Git branch or commit), it creates a new Git branch for each perturbation experiment, applies the specified parameter changes, and commits them on that branch. This means each experiment variant is stored on its own branch in the repository, keeping them isolated and traceable. Researchers can easily track changes, revert if necessary, and even push these branches to a remote repository for collaboration or archival. The branch-based approach ensures that large ensembles are organised and that the provenance of each experiment configuration is captured in version control.

## 3. Consistent and repeatable ensemble generation

By using a scripted approach, the experiment creation process is reproducible. Given the same control setup and the same YAML input file, the generator will always produce identical experiment branches. This consistency helps with debugging and sharing experiment setups - anyone with the YAML specification and base repository can regenerate the ensemble. It eliminates the risk of human error when copying files or editing parameters b# y hand across tens or hundreds of runs.

## 4. Payu integration

The generator is meant to fit into the ACCESS modelling workflow. The generated experiment branches currently has to be used with Payu. In fact, the package defines an optional dependency group for ACCESS-specific tools. While generating the experiments doesn’t require running them, this integration suggests the generator can prepare experiments that are immediately ready to be launched on HPC systems via standard tools.

# Usage
