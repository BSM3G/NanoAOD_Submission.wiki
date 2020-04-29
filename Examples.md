
## Example 0: Z->mu^{+}mu^{-} control region (standard candle continued)
-   Navigate now to <span> NanoAOD\_Submission\_052019/</span>. This is
    your new directory for the purposes of submission.

-   You will submit jobs to condor with <span>remote\_nano.py</span>.

-   Before you submit jobs, execute the following:

    -   <span>./make\_tester.sh</span>

-   When it comes to creating lists of samples over which to run, we
    have options.

    -   I created a file that has a list of pertinent 2016 MC samples
        over which you can run:
        <span>Nano\_SAMPLE\_MC22\_2016.txt</span>. Have a look.

        -   A few things to note:

            -   My preference is to run with the Submission framework
                over the data separately. To do this, you will execute
                the same set of instructions for Submission listed here
                but with <span>Nano\_SAMPLE\_data3\_2016.txt</span>
                replacing <span>Nano\_SAMPLE\_MC22\_2016.txt.</span>

            -   You can search for the samples via DAS (see below).

            -   This list of samples is for the purposes of this
                exercise and IS NOT the most recent data or MC to use.
                When the time comes, ask a friend (*\`\`You’ve got a
                friend in me..."*) which data/MC version to use
                depending on what’s available.

    -   You can use DAS to make your own sample list.

        -   <span> das\_client
            –query="/TT\*/\*05Feb2018\*/NANOAOD\*”</span>; This would
            allow you to search for ttbar in the 2016 MC for this
            processing.

        -   <span> das\_client
            –query="/TT\*/\*05Feb2018\*/NANOAOD\*”$>>$samples.txt</span>;
            This would allow you to pipe that information for ttbar into
            a file called samples.txt.

-   Establish your ANALYSISDIR: <span>export ANALYSISDIR=\
    /uscms/home/$<$username$>$/nobackup/CMSSW\_10\_1\_9/src/NanoAOD\_Analyzer\_052019</span>.
    Note: This could also be added to your .bashrc, if you wish.

**: Before you submit, ensure that your EOS area is properly linked to
your CERN username. If you have never gone through the linking process,
you likely will have to do so. You can utilize the link to follow to
accomplish this:\
https://uscms.org/uscms\_at\_work/computing/LPC/usingEOSAtLPC.shtml**

-   <span> ./remote\_nano.py Nano\_SAMPLE\_MC22\_2016.txt</span>; This
    allows you to make your submissions via condor. You will likely be
    prompted to enter your grid passphrase. Follow the prompts.

-   <span> condor\_q $<$username$>$</span>; This checks the status of
    your condor jobs.

-   Once the jobs are done (i.e. disappear from the queue), you want to
    do the following:

    -   In <span> add\_root\_files2.py</span>, there will be a spot that
        has my username (sstarko). Replace my username with yours.

    -   Save and close the file before moving onward.

-   (wrap full line): <span>./add\_root\_files2.py -i\
    /eos/uscms/store/user/$<$username$>$/run\_2020\_$<$month$>$\_$<$day$>$\_$<$hour$>$\_$<$minute$>$</span>

-   add\_root\_files2.py will produce a file labeled
    ‘output2020\_$<$month$>$\_$<$day$>$\_$<$hour$>$\_$<$minute$>$,’
    where $<$month$>$, $<$day$>$, $<$hour$>$, and $<$minute$>$ will
    appear numerically. This file has the root files you want to use to
    plot.

-   Again, I run over data separately. You execute the same set of
    instructions with the appropriate .txt file now for the data list.

    -   When you get several final root files for SingleMuon data, say
        (campaigns B, C, D, E, F, G, and H), you can hadd them to one
        final ‘SingleMuon.root’ by hand or give them each their own line
        in the Plotter .config (instructions to follow).
