1. Check if psychopy environment already exists
------
$source activate psychopy  

If none, go to step 2. If yes, go to step 3.  

2. Setup a psychopy environment with anaconda and python 2.7
-------
$conda create -n psychopy anaconda python=2.7  

$source activate 

3. Check what version of python (should be 2.7)
---------
$python --version  

If version is not 2.7, follow step 4 below to remove psychopy env then recreate with step 1 and 2

4. Remove existing psychopy env
--------
$source deactivate #to get out of psychopy env  
$conda env remove --name psychopy # removes psychopy env, this takes a while

Now, follow step 1 and 2 again

