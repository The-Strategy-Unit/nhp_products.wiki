⚠️ This wiki is for internal use only ⚠️

# How do the ICB/national level models work?

nhp_model code is a package on GitHub. We tag specific versions of the nhp_model, e.g. v4.2.1.

nhp_model_databricks has as its package dependency the tagged version of nhp_model code, available from GitHub. So for example, you can specify v4.2.1 or v4.1.0 of nhp_model. This is currently specified in the pyproject.toml file.

nhp_model_databricks contains specific Data loading classes for ICB, national and provider level model runs. These tell the nhp_model code to load the data for these runs from Databricks using a UDAL cluster.

nhp_model_databricks repository has functions to run the model on the UDAL virtual machine in `nhp.databricks.run`. You can use these functions via the TUI (instructions in the README) or via the demo `run.ipynb` notebook in the nhp_model_databricks repo.

nhp_model_databricks basically uses the same extracted parquet model data, just samples from it differently. For some of the reference data it reads tables directly from Databricks.

# Current limitations of the ICB/national level models

- We have to manually update all the references to nhp_model versions whenever we launch a new version. 
- Because nhp_model_databricks lives in a separate repo from nhp_model, it could be hard to develop in both simultaneously.
- Some functionality has not been sorted yet in the databricks model at ICB and national level, namely:
    - Inequalities
    - Full model results for OP and ECDS
- Note that Expat/repat is not relevant to ICB/national level models
- Note also that national model samples data at 0.01 by default and [does not scale the results back up](https://github.com/The-Strategy-Unit/nhp_model_databricks/issues/10), which can be confusing.
- The model runs on the UDAL virtual machine, which can time out if inactive. So you will have to keep the UDAL virtual machine active during the model runtime. This is about 1.5-2 hours for the ICB model run.

# How do I run a local/national/ICB level run using nhp_model_databricks on UDAL?

1. Log into UDAL :-)
1. At the terminal:
    1. `cd` to a suitable location
    1. `git clone git@github.com:The-Strategy-Unit/nhp_model_databricks.git`
    1. `cd nhp_model_databricks`
    1. `git pull` to ensure you have the latest version
1. Prepare your params and store these in a `param_files` folder of the repo directory. Note [the handy new functions][nm_params] in nhp_model.
1. Follow the instructions in the README on the `main` branch of `nhp_model_databricks`. Namely, at the terminal:
    1. create and edit a `.env` file, adding the necessary values (DS colleagues can supply these)
    1. `databricks auth login` and follow instructions to authenticate with databricks
    1. `uv sync` (repeat if any errors occur, until it shows as complete)
    1. `uv run nhp_databricks_tui`
    1. Wait for the TUI interface to come up (it can take several seconds to appear)

env vars: get the cluster id by looking at compute available to you in databricks, clicking on one of the clusters that you want to use, then copying the id from the browsers url

⚠️⏱️ The model runs on the UDAL virtual machine, which can time out if inactive. So you will have to keep the UDAL virtual machine active during the model runtime. This is about 1.5-2 hours for the ICB model run.

[nm_params]: https://connect.strategyunitwm.nhs.uk/nhp/model_documentation/#generating-sample-parameters


# How to develop ICB/national level models 

(this information is correct as of October 2026 - it's very flawed but we're working on improving this)

1. Develop in nhp_model. 
1. Once PR approved and pushed to main, when working in nhp_model_databricks, you need to change references to a specific nhp_model version e.g. v4.2.1 to main instead. 
1. Make your changes to the code in nhp_model_databricks. 
1. If nhp_model_databricks runs successfully, make PR