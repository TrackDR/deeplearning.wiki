Installed with Anaconda3-2020.07-Windows-x86_64.exe

**For linux run this:**

export ANANCONDASH=Anaconda3-2020.07-Linux-x86_64.sh

wget https://repo.anaconda.com/archive/$ANANCONDASH

chmod +x /home/$user/$ANANCONDASH

/home/$user/$ANANCONDASH


**Commands I ran in the anaconda prompt:**

conda update conda

conda update anaconda

conda update python

conda update --all

conda create --name tf-gpu

conda info --envs

conda activate tf-gpu

conda install tensorflow-gpu

conda install scikit-image

conda install ipykernel jupyter

conda install pandas

conda install scikit-learn

conda install spyder

OPTIONAL: pip install tf-nightly

python -m ipykernel install --user --name tf-gpu --display-name "TensorFlow-GPU-2.1.0"

