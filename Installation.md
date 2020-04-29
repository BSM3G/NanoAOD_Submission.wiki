### Getting the NanoAOD Submission framework

* In `CMSSW_10_2_18/src`, clone the Submission repository:
```
git clone https://github.com/VandyHEP/NanoAOD_Submission.git
```

### Quick start

* The script that we use to submit jobs to the cluster is `remote_nano.py`. It will take as an input a text file which contains the list of samples you wish to analyze. 

* Before you submit jobs, execute the following:
```
./make_tester.sh
```
* Establish your analysis directory by setting the environment variable `ANALYSISDIR`:
```
export ANALYSISDIR=/uscms/home/<username>/nobackup/CMSSW_10_2_18/src/NanoAOD_Analyzer
```
To avoid doing this every time you log into a new session, you can add this line to your `~/.bashrc` file.
