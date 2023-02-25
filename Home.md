# What is yano?

yano is a python repository providing easy access to datasets for unsupervised anomaly detection research

# Why not simply load datasets manually?

Good research requires good statistics. And to get meaningful insights, you need more than only a few datasets. But collecting these can take time, and requires reading many different formats. Instead you can use yano, with its easy-to-use API, and load the highest number of datasets directly, with a strong focus on reproducibility.

# Quick start

`

    from yano.symbols import *
    from yano.symbols import *

    condition=number_of_samples>100 & #See Dataset filtering
              number_of_features<200

    print("Found",len(condition),"Datasets")

    for d, training_data, test_data, test_labels in pipeline(condition,split, normalize("minmax")): #see Processing functions
        print(d,training_data.shape)
        ...
`

# Next Steps

Dataset filtering
Processing functions
Philosophy






