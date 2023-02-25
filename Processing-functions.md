# Processing functions

After creating a condition, you can iterate over this condition to get the datasets.

`

    for dataset in condition:
        print(dataset.key,dataset.getx().shape,dataset.gety().shape)


`

But since the next steps are usually the same, we also implement a simple way to continue from here.

We implement modifiers that can be applied to the condition to change it.
For example shuffle shuffles the sample order, while nonconst removes useless features. These modifiers can be stacked in arbitrary order.


`

    from yano.iter import *

    for dataset in nonconst(shuffle(condition)):
        print(dataset.key,dataset.getx().shape,dataset.gety().shape)


`

But since this can get hard to read quickly, we add the pipeline function to collect the modifiers.

`

    from yano.iter import *

    for dataset in pipeline(condition,nonconst,shuffle):
        print(dataset.key,dataset.getx().shape,dataset.gety().shape)


`

The modifiers we implement are
* split    (Applies a train test split to the data. Adds training_data, test_data, test_labels to the loop)
* crossval(n_folds=5)    (Similar to split, but does so n_folds times)
* nonconst    (Removes constant features)
* shuffle    (Shuffles the data order. Is seeded, so that the dataset is the same every time this is called)
* normalize(method="zscore")    (Normalizes the data using method. Understands "zscore" or "minmax". If a split is applied, calculates the normalization constants only on the training data)

# Example

`

    from yano.iter import *
    
    condition=...

    for d, x, tx, ty in pipeline(condition, split, nonconst, normalize("minmax"):
        ...



`













