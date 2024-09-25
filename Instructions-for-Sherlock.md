These instructions are specific for the Stanford GP229 Course. 
# Logging into Sherlock
`ssh -X <YourSUNetID>@login.sherlock.stanford.edu`

The `-X` is necessary for enabling X11 graphics forwarding. 

After logging in, you will be on a login node that is unsuitable for any computing work. We request an interactive compute node with

`sdev -p serc -t 01:10:10`

which will grant us an interactive compute node in the `serc` partition with time limit for 1 hour and 10 minutes and 10 seconds. Adjust the time as needed, but keep in mind you may have to wait longer if you ask for more time.

# Installation
After logging into Sherlock and requesting an interactive compute node,

`cd $SCRATCH`

The `$SCRATCH` directory provides faster I/O (input/output), but contents there will be automatically purged every 90 days. So, if you want to save any content for use after this course, please remember to move them elsewhere.

We obtain the code from GitHub:

`git clone https://github.com/wenqiang-geophys/rupt2Dquad.git`

Please make sure to use the command above as this will allow you to get additional files easily when we add them later in the quarter (See **Update the code** below).

Change into the downloaded directory:

`cd rupt2dquad`

Compile the code by 

`bash build_on_sherlock.sh`

You may need to give the file execute permission:

`chmod +x build_on_sherlock.sh`

After a successful build, an executable `exe_solver` should appear in the `bin` directory. 

# Running
These instructions are for the example `tpv14` within the `gp229` folder. 

As the course progresses, we will put more simulation cases into the `gp229` folder. 










