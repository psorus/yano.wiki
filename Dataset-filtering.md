# Dataset filtering

Instead of choosing datasets by their name, we suggest choosing them by their features.

If your algorithm does not work on categorical features, demand they are absent. If it runs slowly if there are to many training samples, give a limit to the size of the dataset.

This produces comparisons that are more comparable and does not require you to research every dataset before applying your algorithm.

Using the usual python syntax, we provide a list of symbols that can be combined into a logical construct. Later you can iterate this construct to get all datasets found. Every symbol can be imported from yano.symbols.
We allow arbitrarily complicated logical constructs. Our only restriction stems from the way python is written. The keywords AND, OR and NOT convert their output to booleans. So instead we use &, | and ~ for this.

The symbols we implement are:
* name (The name of the dataset, to exclude specific datasets)
* number_of_features
* number_of_samples
* categorical (The number of categorical features)
* numeric (The number of numeric features)
* index (If some datasets are correlated, this enumerates them)

We add an index variable, for those datasets that are correlated (For example mnist with different numbers considered normal). By demanding that this variable is zero, it allows to filter out correlated datasets. This can be useful, as correlated datasets don't provide much new information.


# Example

Here we filter datasets to test a modification of a kNN algorithm

`


    condition= ~index    #remove correlated datasets
    & number_of_features<100    #kNN is susceptible to the curse of dimensionality, so its more interesting to compare it when the number of features is low
    & number_of_samples<1000    #kNN gets slow when we use to many training samples
    & ~categorical    #remove all categorical datasets

    print("Found",len(condition),"Datasets")


`



