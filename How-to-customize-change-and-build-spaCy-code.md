1. need to git clone the branch you want from spacy github
--example use git clone -b v2.0.9 url...
2. then need to siwtch to your virtual environment and then do export PYTHONPATH='pwd'
3 then need to store all the dependecies offered by space
--use pip3 install -r requirements.txt
4. need to make the change of the source code 
   and build it use python3 setup.py build_ext --inplace
5. then need to install your build
   use sudo python3 setup.py install.

