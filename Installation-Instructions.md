# Prerequisites 

Please ensure that the following packages are already installed on your computer before starting this project 

```
python 3.10 
miniconda3 or anaconda3 
```

# Creating the Environment 

Run `conda create` to create the new environment with python 3.10 installed  

```
conda create -n <my_env> python==3.10
```

```
# Example 

conda create -n eda_env python==3.10 

```

# Activating the Environment 

After creating the environment, we must activate it to use it. 

Inside your terminal, run the following command 

```
conda activate <my_env>
```

```
# Example 

conda activate eda_env
```

# Install Pip 
Next we must install Pip inside the new environment, please run. 

```
conda install pip 

``` 

To install the `pip` library 


Afterwards run 

```
pip install -r requirements.txt 

``` 

To install all of the packages needed for this project. 


