# No Terminal? No Cry?

Welcome to my repository on discounted cash flow analysis! This is the full documentation in details, which is not covered in the README. It is going to be a step-by-step guide, so hopefully it can be easily understood. Don't worry if you are new to Python, because I am too! Also don't worry if you are not coming from finance background since I will try to cover it bit-by-bit either. Check my [Medium story](https://medium.com/@lukmanedwindra/discounted-cash-flow-analysis-from-publicly-listed-companies-data-in-indonesia-18195fcdc36a) too, which is aimed for general readers. So, have fun!

## How to Start?

First thing first, clone this repository into your machine. It could be placed under sub-directory that you want. For example, copy the following and run in your command line or terminal:

```
cd ~
mkdir github-repository
cd ./github-repository
git clone https://github.com/ledwindra/discounted-cash-flow.git
cd ./discounted-cash-flow
ls
```

## Requirements

This repository is written using Python 3.7.3. But it should be okay for earlier Python as long as it is Python 3. In fact, Python 2.7 will stop its support starting 1 January 2020, so I won't bother that. In case you haven't installed Python in your machine, proceed to [this page](https://www.python.org/downloads/). After that, install [Anaconda](https://www.anaconda.com/distribution/) as I wrote the notebook using Jupyter Lab.

After installing Python and Anaconda, we need to install the required modules as well. In the home directory, there is a file named requirements.txt which will install all of the modules using pip. Copy the following and run using your command prompt/terminal:

```
pip install -r requirements.txt
```

## Structure

The folder structure is as follows:

```
├───financial-statements
├───input
│   └─── some .csv fils
├───output
│   └─── output file as .csv
├───src
```

Following are the explanations for each sub-directory:

1. ```financial-statement``` contains .csv files for each company's financial statements which consist of company profile, balance sheet, income statement, and cash flow statement,
2. ```input``` contains .csv file which summarizes will be the input files for the analysis, which are derived from ```financial-statement```,
3. ```output``` contains final dataframe in .csv format,
4. ```src``` contains Python scripts than are used to pre-process data before jumping to the analysis,

## Getting Input Data

Before we analyze the data using Jupyter Lab, we should get the input data, which are stored under ```input``` folder. To do that, we need to run the Python scripts under ```src``` folder, each will generate general information, balance sheet, income statement, and cash flow statement.

To get things done easily, we just need to run the Shell script using ```run-example.sh```. Copy and run the following in your command line or terminal:

```
chmod +x run-example.sh
sh run-example.sh
```

After successfully running this Shell script, we are now able to start analyzing the data using Jupyter Lab.

## Analysis

We will begin the analysis using ```discounted-cash-flow.ipynb``` file. To start Jupyter Lab, copy and run the following in your Anaconda Prompt or terminal:

```
cd ~/github-repository/discounted-cash-flow
jupyter lab
```

In the notebook, I explain on how I get the result step-by-step, combined with the references and theoretical background behind the analysis. Basically I create some functions to generate the required variables for obtaining companies' fair values, which is the essential of discounted cash flow analysis. The output file can be seen under ```output``` folder, which is in .csv format.