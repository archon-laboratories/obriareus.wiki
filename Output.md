Obriareus has several different methods of outputting its results:

### Console:

When runnning, basic, rounded results are outputted to console. This allows users to confirm the program is running and generating results. For each budget in each distribution, the name of the algorithm is displayed, along with any input arguments that algorithm might have in brackets, followed by the normalized and absolute performance of that algorithm.
```
e-First:           [.1]: -1.085 105.382
```

### File:
Obriareus also write output to a file. Each disribution in each dataset will produce an output file, but the naming convention `datasetName_distribution_type.txt`. Type is either `normalized` or `absolute`, depending on what data is contained in the file. The data is formatted with one line per budget, with all values seperated by commas. The first value in each line is the budget that the data for the line corrosponds to. Each subsequent value is the data for an algorithm's performance. The data is listed in the order algorithms are initialized in the dataset.

### Graphs: *[Warning: Experimental]*
Finally, Obriareus uses a library called [JavaPlot](http://javaplot.panayotis.com/) to generate graphs of the output with gnuplot. Graphs are outputted to the `graphs/` directory, under `output/`. It should be noted that this feature is highly experimental, and might break Obraiareus if gnuplot is not installed in the default location. It is not included in a release build as of yet, and will not be until it is considered stable. Compile at your own risk.
