Under construction. Description of CLI scripts.

# Description
The cli section is the entrypoint for those who wish to control the workflows (and therefore the resources) from the command line. Each script (save one) corresponds to a separate pipeline, will self orient, and submit a specified number of jobs to the slurm scheduler.

# Checks - checks.py
Rather than corresponding to a dedicated pipeline, checks.py is a preparatory script. This script will check the state of the specified project directory against a dictionary of expected files in order to generate logs/completed_preprocessing.tsv. The remaining scripts orient with tsv output. The checks.py script is written to be executed both locally, to index data found on the NAS, and remotely, to index data found on the HPC. Each execution initiates a git pull, then the completed_preprocessing.tsv is updated, and the script concludes with a git commit and push. In this way, the GitHub repo can serve as the go-between for the NAS and HPC. The value of each cell is the timestamp from when the detected file was generated.

checks.py only orients to participants who have not been excluded or withdrawn, according to github.com/emu-project/data_pulling/data_pulling/data/pseudo_guid_list.csv. This was decided instead of orienting to all subjects in a certain directory, say BIDS/dset, to help make sure that only consented data is included in analyses. Given the note below, logs/completed_preprocessing should be regenerated periodically to make sure that current consent is reflected in this document.

**Note** -- checks.py only checks blank fields, only appends. In this way you can index partial datasets in two locations (HPC, NAS) and have one comprehensive file. This note is particularly relevant when new fields are added to logs/completed_preprocessing.tsv, requiring a new dataframe to be generated.

Finally, as a special feature, the module resources.reports.check_complete.check_preproc can also be used to check if a single subject has all the required data. The report will be reflected in an updated logs/completed_preprocessing.tsv. Maybe this is useful?

## Usage
Usage ought to be quite simple, the only required argument [-t] needing a personal access token to github.com/emu-project (for cloning pseudo_guid_list.csv as well as managing logs/completed_preprocessing.tsv). It is recommended to set the PAT as a global variable in your environment for ease of use. The [-p] option will also be useful for deciding which directory to index.

`python checks.py -t $TOKEN_GITHUB_EMU`